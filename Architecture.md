# Architecture Overview

AISMixer currently runs as one long-lived Python service process. The data plane is continuous; the local routing control plane is optional and disabled unless explicitly configured.

Coordinator, ingress-worker, and egress-worker processes, IPC state distribution, and native processing are future directions rather than current runtime components.

## Runtime map

```text
plain UDP producers              UDPSEC producers
        |                               |
 normalization             transcript authentication,
                            ECDHE, confirmation, decryption
        |                               |
        +---- immutable IngressFrame ---+
                        |
              ingress input queues
                        |
                  ingress fan-in
                        |
             shared processor queue
                        |
                 processor stage
 compatibility coercion, snapshot acquisition,
       and numeric target-only matching
                        |
             PythonDataPlaneProcessor
 bytes-native scan, parsing, assembly, TAG context,
        deduplication, and output construction
                        |
              ordered OutputBatch
       exact bytes + numeric target IDs
                        |
             private completion barrier
                        |
                   egress stage
                        |
     sequential Forwarder.send_to_ids() dispatch
                        |
                    Forwarder

aismixerctl -> Unix socket -> control protocol -> RoutingState
```

## Major components

| Component | Responsibility |
|---|---|
| `aismixer.py` | Loads startup configuration; creates runtime queues; wires ingress fan-in, processor, and egress stages; supervises essential process-local tasks; and starts the optional routing-control service. |
| `nmea_sproxy` | Station-side process that maps one local UDP or serial input to one configured UDPSEC or explicit plain UDP output. |
| `aismixerctl.py` | CLI client for the local routing-control socket. It sends control requests; it does not compile or install routes itself. |
| `core/data_plane.py` | Defines immutable `ProcessingSnapshot`, `ProcessorOutput`, and `OutputBatch` values plus the synchronous `DataPlaneProcessor.process(frame, snapshot)` protocol. |
| `core/python_data_plane.py` | Implements `PythonDataPlaneProcessor`, the sole production data-plane processor and behavioural Python reference implementation. |
| `core/output_builder.py` | Constructs each complete TAG-plus-NMEA output as exact immutable bytes with one CRLF and one UTF-8 encoding. |
| `core/ingress_frame.py` | Defines immutable ingress frames, explicit payload text modes, producer helpers, and the legacy compatibility adapter. |
| `core/nmea_scanner.py` | Scans frame bytes and returns immutable half-open sentence and TAG spans. |
| `core/parsed_sentence.py` | Parses fragment and relevant TAG metadata once while retaining the originating frame and spans. |
| `assembler.py` | Owns multipart NMEA fragment groups, shared parsed/string lifecycle outcomes, limits, and assembler statistics. |
| `dedup.py` | Owns the process-local duplicate cache and global or explicit target scopes. |
| `meta_writer.py` | Constructs outbound NMEA TAG blocks and their checksums. |
| `core/routing.py` | Resolves logical zones and compiles ordered string-facing routes into an immutable numeric target-only production plan. |
| `core/routing_state.py` | Owns the current process-local routing snapshot and generation. |
| `core/routing_control.py` | Validates a complete candidate and atomically replaces or disables routing state. |
| `core/routing_control_protocol.py` | Implements the versioned JSON request/response methods and errors. |
| `core/routing_control_unix.py` | Provides POSIX Unix-domain NDJSON framing and socket lifecycle. |
| `forwarder.py` | Owns the immutable dense numeric registry for every UDP destination, the external-name mapping for named targets, socket creation, and UDP dispatch. |
| `aismixer_secure.py` | Implements UDPSEC server-side transcript authentication, ephemeral ECDHE, directional key derivation, pending confirmation and promotion, authenticated decryption, bounded secure state, and secure ingress frames. |

## UDPSEC establishment and state ownership

`nmea_sproxy` is the station-side client and AISMixer secure ingress is the
server-side endpoint:

```text
signed ClientHello with fresh client ephemeral P-256 key
    -> authenticate transcript and admit handshake replay identity
    -> derive independent C2S and S2C keys
    -> install pending session; preserve any active same-address session
    -> decrypt and strictly validate C2S sequence-zero ping
    -> admit its nonce and atomically promote pending to active
    -> replace the old active same-address session, if any
    -> return encrypted S2C sequence-zero pong
    -> client authenticates pong and marks the session established
```

A ServerHello creates pending state; it does not immediately replace active
state. `SecureState` owns bounded handshake replay records, pending sessions,
active sessions, and the private accepted-nonce state of each pending or active
session. Pending and active sessions are both identified by the complete
observed UDP peer socket address and own separate client-to-server and
server-to-client AES-256-GCM contexts.

Only fully validated secure NMEA data under an active session becomes an
immutable `IngressFrame`. The frame then enters the same current ingress,
processor, and ordered-egress boundary as any other accepted frame. See
[Secure UDP and nmea_sproxy](Secure-UDP-and-nmea-sproxy) for the exchange and
[UDPSEC Security and State](Security-Model) for security scope.

## Data plane

### 1. Produce and fan in a frame

The built-in plain UDP and UDPSEC adapters create immutable `IngressFrame`
objects. The UDPSEC adapter does so only after active-session authentication,
decryption, replay checks, and secure-message validation. A frame carries
payload bytes, an internal routing `source_id`, an optional alias candidate for
emitted TAG `s`, a remote IP where available, an assembler identity, ingress
kind, and an explicit `PayloadTextMode`.

Plain UDP preserves its historical UTF-8-ignore decode and Unicode `strip()`
normalization before the normalized text is re-encoded. UDPSEC text is not
stripped and uses surrogate-preserving conversion. Each producer has a private
input queue. Ingress fan-in transports queue items unchanged into the shared
processor queue; it performs no compatibility coercion, parsing, routing,
assembly, deduplication, or sending.

Fan-in owns one private reader task per input queue. Those readers are
supervised as part of fan-in and cannot outlive it. With no input queues,
fan-in remains idle until cancellation.

Plain UDP and UDPSEC do not use identical identities:

| Concern | Plain UDP | UDPSEC |
|---|---|---|
| Routing `source_id` | Configured input ID, mapped alias, or remote IP, prefixed with `udp:` | Authenticated station ID, prefixed with `udpsec:` |
| Runtime assembler identity | Observed peer IP and port | Observed peer IP and port |
| TAG `s` candidate | Configured input ID, alias map, ingress TAG, or remote IP according to policy | Listener alias or authenticated station ID according to policy |

Changing a source port can therefore create a new assembler identity even when routing identity is unchanged.

### 2. Coerce input and capture one snapshot

The processor stage accepts a direct `IngressFrame` by object identity. Legacy
`IngressEvent` remains supported through one adapter when `raw_line` is a
string, including a string subclass. A compatibility event with a non-string
payload and any unsupported queue item are ignored before routing-snapshot
acquisition, processor invocation, extraction, assembly, or deduplication.
The stage continues with later items.

For every accepted frame, the processor stage captures exactly one immutable
snapshot from the process-local `RoutingState`. With an active table,
orchestration calls `match_target_ids(frame.source_id)` once and builds a
`PER_TARGET` `ProcessingSnapshot` from the resulting ordered numeric IDs. With
no active table, it builds a `GLOBAL` snapshot containing all numeric
forwarder IDs, including IDs assigned to unnamed legacy destinations.

`ProcessingSnapshot` is the immutable processor view for that frame. It
contains only the routing generation, deduplication mode, and resolved numeric
target tuple; it contains no `RoutingTable`, name mapping, transport, queue,
`Future`, or asyncio object and is not itself the compiled routing program.
The configured `DataPlaneProcessor` is then invoked exactly once. A concurrent
control update affects a later accepted frame, not the frame already in
progress.

### 3. Process synchronously

The bytes-native scanner finds supported `!AIVDM` and `!AIVDO` sentences in
input order and returns immutable half-open spans into the original frame
payload. It recognizes checksum-field syntax but does not recompute the NMEA
checksum. A TAG block belongs to a sentence only when its closing backslash
immediately precedes that sentence.

`ParsedSentence` retains the frame and spans while parsing fragment and
relevant TAG fields once. Production calls `feed_parsed_outcome()`.
Single-sentence input uses the assembler's state-free fast path. Multipart
fragments enter a group keyed by assembler identity plus NMEA sequential ID,
channel, and declared total. The Python assembler still materializes and stores
sentence strings; it is not bytes-native.

`PythonDataPlaneProcessor` performs scanning, parsing, assembly, multipart
metadata handling, deduplication, and output construction synchronously. It
returns one complete ordered `OutputBatch` for the frame before asynchronous
egress begins.

### 4. Keep state ownership explicit

The assembler owns multipart fragment groups. `PythonDataPlaneProcessor`
separately owns its assembler, deduplicator, processing configuration, and
multipart output TAG `s`, `c`, and `g` contexts keyed by `AssemblyKey`. It
consumes every key reported as discarded before observing metadata on the
current arrival, preventing a new generation from inheriting stale context.

The processor does not own ingress queues, asyncio tasks, network sockets,
forwarders, mutable routing-state replacement, coordinator or worker
processes, IPC, or native bindings. The processor stage owns snapshot
acquisition and invocation; the egress stage owns asynchronous dispatch;
`Forwarder` owns UDP destinations and transports.

### 5. Deduplicate and construct the batch

A single message is deduplicated by its exact extracted sentence. A completed multipart message is decided once using its ordered tuple of exact sentences.

`PythonDataPlaneProcessor` creates ordered, transport-independent
`ProcessorOutput` values, not one output per destination. Each value contains
one fully formatted immutable `bytes` sentence and its explicit ordered tuple
of numeric egress target IDs. An empty target tuple is valid.

In `GLOBAL` mode, one global deduplication decision governs output and every
eligible `ProcessorOutput` carries the complete numeric destination registry.
In `PER_TARGET` mode, each matched numeric ID is an independent deduplication
scope and only eligible IDs are retained on the output.

`OutputBatch` is the public ordered processor result and contains only
`ProcessorOutput` values. An empty batch is valid and completes locally. A
non-empty batch crosses a private processor-to-egress envelope, and the
processor stage waits on its runtime completion barrier before consuming the
next ingress item. Neither the envelope nor its `Future` is part of
`OutputBatch`. Empty targets have different `GLOBAL` and `PER_TARGET`
semantics; see [Empty-target semantics](Data-Plane#empty-target-semantics) for
the architectural distinction and the
[behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md)
for exact edge cases.

### 6. Build exact bytes and dispatch through egress

`core.output_builder.build_output_bytes()` is the sole production output
builder. It delegates TAG formatting and checksum work to the canonical meta
writer, appends exactly one CRLF to the complete TAG-plus-NMEA text, and
encodes that sentence to UTF-8 once. Multipart fragments remain separate
payloads; a complete group is never concatenated into one network payload.

The egress stage walks `OutputBatch.outputs` sequentially. Every production
output is dispatched through
`Forwarder.send_to_ids(output.target_ids, output.message)`, whose selected
destinations are also visited sequentially. `Forwarder` receives bytes and
does not encode or normalize them; it passes the same bytes object to every
selected destination. Debug decoding changes only a display view.
`Forwarder.send()` and string-targeted `send_to()` remain compatibility APIs,
not production orchestration paths.

A dispatch failure prevents later outputs in the batch from being attempted.
Already completed processor effects are not rolled back, and no later frame is
processed after processor or egress failure. The private completion signal is
an in-process ordering barrier, not an ingress or network-delivery
acknowledgement. The current implementation provides no restart, retry,
rollback, replay, transaction, or delivery guarantee.

### 7. Supervise the process-local runtime

One supervisor owns every essential top-level task: the plain UDP producers,
UDPSEC producers, ingress fan-in, processor stage, and egress stage. The first
real failure propagates; unexpected normal return or internal cancellation
becomes a role-named runtime failure. External cancellation is re-raised as
`CancelledError`. In all cases, siblings are cancelled and awaited and their
outcomes are retrieved.

Tasks are created from lazy, role-named specifications. Partial task-creation
failure cleans already-created tasks and closes the rejected coroutine.
UDPSEC closes its owned socket after bind failure, runtime failure, or
cancellation.

This is single-process asyncio task supervision. It does not provide
cross-process supervision, worker restart policy, automatic service restart,
delivery retry, or durable recovery. A systemd unit may independently restart
the whole service according to its own policy; that is not part of the
processor contract.

See
[Data Representation, Processor, and Runtime Boundary](Data-Representation-and-Processing-Boundary),
[Processing and Routing Model](Data-Plane),
[Multipart NMEA Assembly](Multipart-NMEA-Assembly),
[TAG Handling](TAG-Handling), and [Deduplication](Deduplication).

## Control plane

The opt-in control path is:

```text
aismixerctl
    |
POSIX Unix-domain socket
    |
NDJSON protocol
    |
candidate compilation and validation
    |
atomic RoutingState replacement
```

The current protocol supports:

| Method | Effect |
|---|---|
| `routing.status` | Reads the current generation and compact routing summary. |
| `routing.replace` | Validates and atomically installs a complete candidate routing section. |
| `routing.disable` | Installs a snapshot with no table, returning the process to legacy broadcast behavior. |

`expected_generation` provides optimistic stale-update protection. An invalid candidate or stale generation leaves the active snapshot unchanged.

The control plane:

- does not rewrite `config.yaml`;
- does not create or remove ingress or egress adapters;
- does not persist or distribute routing state;
- has no application-level control token; and
- currently relies on filesystem ownership, group, and mode for authorization.

See [Runtime Routing Control](Runtime-Routing-Control).

## Component boundaries

- `nmea_sproxy` does not mix streams, fan out, route, deduplicate, assemble multipart messages, or rewrite TAG metadata.
- The assembler does not own output TAG `s`, `c`, or `g` context;
  `PythonDataPlaneProcessor` does.
- Routing `source_id` is internal and remains separate from emitted TAG `s`.
- UDPSEC station identity is cryptographic transport identity; TAG metadata and plain UDP source IP are not.
- Configuration, status, control, CLI output, and `RouteDefinition.to` remain
  string-facing. Numeric egress IDs are dense process-local registry positions,
  not configuration values or stable external identifiers.
- Routing updates can select only named UDP targets already present in the running process.
- Runtime state is process-local and non-durable. Restart reconstructs it from startup configuration and new traffic.

The comparative ownership model is documented in [State, Lifecycle, and Limits](State-Lifecycle-and-Limits). Exact observable edge cases remain normative in the [behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md).
