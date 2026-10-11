# Architecture Overview

The `aismixer` service currently runs as one long-lived Python process. The data
plane is continuous; the local runtime control plane is optional and disabled
unless explicitly configured.

Coordinator, ingress-worker, processor-worker, and egress-worker processes,
IPC state distribution, and native processing are future directions rather
than current runtime components.

## Runtime map

```text
plain UDP producers              UDPSEC producers
        |                               |
 normalization             authentication, ECDHE,
                            confirmation, decryption
        |                               |
        +---- immutable IngressFrame ---+
                        |
       private bounded ingress queues
             1024 items per input
                        |
                  ingress fan-in
                        |
         bounded processing admission
                 1024 items
                        |
 capacity permit -> routing snapshot -> ProcessingWorkItem
                        |
             PythonDataPlaneProcessor
 bytes-native scan, parsing, assembly, TAG context,
        deduplication, and output construction
                        |
              ordered OutputBatch
       exact bytes + numeric target IDs
                        |
                 non-empty only
                        |
          bounded egress handoff
                  1 batch
                        |
                   egress stage
                        |
     sequential Forwarder.send_to_ids() dispatch
                        |
                    Forwarder

aismixerctl -> Unix socket -> control protocol
                                |       |
                         RoutingState  runtime statistics
```

An empty `OutputBatch` completes locally without entering the egress queue.
Only a non-empty batch uses the bounded handoff and completion barrier shown
above.

## Current and future process boundary

The map above is implemented inside **one OS process**:

```text
aismixer service process
|
+-- UDP / UDPSEC producer tasks
+-- private ingress queues and fan-in readers
+-- bounded processing admission
+-- one PythonDataPlaneProcessor and one processor-stage task
+-- bounded egress handoff and one egress-stage task
`-- optional local control server
```

The Worker Readiness work made those in-process boundaries bounded, explicitly
owned, and observable so they can support later separation. It did not perform
that separation: worker readiness is implemented; worker processes are not.

The current Roadmap direction, not an implemented or fixed final architecture,
is:

```text
Coordinator
|-- ingress workers
|-- processor worker(s)
`-- egress workers
```

That future work would still need IPC, cross-process snapshot distribution and
supervision, restart/recovery policy, metrics aggregation, and eventual native
processor bindings. None of those process components or native artifacts
exists today. See [Roadmap](Roadmap) and
[Native-Ready Reference Foundation](Native-Ready-Reference-Foundation).

## Major components

| Component | Responsibility |
|---|---|
| `aismixer.py` | Loads startup configuration; creates bounded runtime queues and metric owners; binds admitted work; wires ingress fan-in, processor, and egress stages; supervises essential process-local tasks; and starts the optional control service. |
| `nmea_sproxy` | Station-side process that maps one local UDP or serial input to one configured UDPSEC or explicit plain UDP output. |
| `aismixerctl.py` | One-shot CLI and interactive shell for routing operations and read-only runtime statistics. It sends control requests; it does not compile or install routes itself. |
| `core/data_plane.py` | Defines immutable `ProcessingSnapshot`, `ProcessingWorkItem`, `ProcessorOutput`, and `OutputBatch` values plus the synchronous `DataPlaneProcessor.process(frame, snapshot)` protocol and reset boundary. |
| `core/python_data_plane.py` | Implements `PythonDataPlaneProcessor`, the sole production data-plane processor and behavioural Python reference implementation. |
| `core/metrics.py` | Defines immutable queue, processor, egress-operation, input-traffic, output-traffic, and aggregate runtime snapshot values. |
| `core/runtime_statistics.py` | Owns input traffic accounting and pulls fresh snapshots from the current runtime component owners. |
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
| `aismixer_secure.py` | Implements the UDPSECv2 server: transcript authentication, ephemeral ECDHE, directional key derivation, pending confirmation and promotion, session locators, in-session key-epoch refresh, authenticated path migration, per-epoch replay ledgers, bounded secure state, and secure ingress frames. |
| `core/udpsec_protocol.py` | Defines UDPSEC wire values, packet codecs, and strict control-message validation shared by the server and `nmea_sproxy`. |

## UDPSEC establishment and state ownership

`nmea_sproxy` is the station-side client, and the secure ingress endpoint in
`aismixer` is server-side:

```text
signed ClientHello (protocol version 2) with a fresh ephemeral P-256 key
    -> source policy, clock window, station authorization, signature check
    -> admit the handshake replay identity
    -> mint a session locator, then derive independent C2S and S2C keys
    -> install a pending session; any existing active session is untouched
    -> decrypt and strictly validate the C2S sequence-zero ping
    -> admit its nonce and promote pending to an active LogicalSession
    -> return the encrypted S2C sequence-zero pong
    -> client authenticates the pong and marks the session established
```

`SecureState` owns bounded handshake replay records, pending sessions, and
active sessions. A pending candidate is keyed by its listener and exact peer
address. An established **LogicalSession** is keyed by its listener and its
mixer-issued session locator, not by the address, and owns:

- a current **key epoch**: directional AES-256-GCM keys and that epoch's replay
  ledger, replaced in place by an in-session key-epoch refresh; and
- a **path state**: the active path that receives replies, plus at most one
  migration candidate and one retired path, changed in place by an
  authenticated path migration.

Only fully validated secure NMEA from a live session becomes an immutable
`IngressFrame`. Such frames use the session's assembly namespace as their
assembler identity, so multipart reassembly follows the session across key
refreshes and path changes. They also carry their admission time: the processor
refuses, before assembly, a UDPSEC frame that waited more than 20 seconds
between admission and processing. Otherwise the frame follows the same
ingress, processor, and ordered-egress path as any other. See [UDPSECv2 Secure Transport](UDPSECv2) for
the protocol and [Security Model](Security-Model) for its scope.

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
bounded ingress queue with a default capacity of 1024 items. A producer waits
when that queue is full; the `aismixer` runtime has no drop-on-full branch for
these stage queues.

Fan-in owns one private reader task per input queue. A reader coerces a direct
frame or valid legacy compatibility item, then waits for shared processing
admission. Private queues prevent one input's queued backlog from consuming
another input's private capacity, but they do not guarantee scheduling
fairness or total arrival order between inputs. A reader may dequeue and hold
one supported frame while waiting, so queue depth is not the complete amount
of in-flight work. Readers are supervised as part of fan-in and cannot outlive
it. With no input queues, fan-in remains idle until cancellation.

These capacities count items, not bytes. They are also separate from the
serial-input queue inside `nmea_sproxy`, which has its own documented overflow
policy.

Plain UDP and UDPSEC do not use identical identities:

| Concern | Plain UDP | UDPSEC |
|---|---|---|
| Routing `source_id` | Configured input ID, mapped alias, or remote IP, prefixed with `udp:` | Authenticated station ID, prefixed with `udpsec:` |
| Runtime assembler identity | Observed peer IP and port | The authenticated session's assembly namespace |
| TAG `s` candidate | Configured input ID, alias map, ingress TAG, or remote IP according to policy | Listener alias or authenticated station ID according to policy |

For plain UDP, a changed source port therefore creates a new assembler
identity even when routing identity is unchanged. For UDPSEC, multipart
correlation follows the session rather than its current address.

### 2. Admit and bind one work item

Fan-in accepts a direct `IngressFrame` by object identity. Legacy
`IngressEvent` remains supported through one adapter when `raw_line` is a
string, including a string subclass. A compatibility event with a non-string
payload and any unsupported queue item are ignored before processing
admission, routing-snapshot acquisition, processor invocation, extraction,
assembly, or deduplication. The reader continues with later items.

Shared processing admission has a default capacity of 1024 items. Its order is
semantically important:

```text
reserve processing capacity
    -> read the current routing snapshot
    -> match numeric target IDs when routing is enabled
    -> construct ProcessingSnapshot
    -> bind frame + snapshot into ProcessingWorkItem
    -> insert the work item without an intervening await
```

While a frame waits for the capacity permit, it has captured no routing state.
A successful `routing.replace` or `routing.disable` can therefore affect that
waiting frame. Once admitted, the immutable work item keeps its bound routing
generation, deduplication mode, and numeric target IDs.

With an active table, binding calls `match_target_ids(frame.source_id)` once
and builds a `PER_TARGET` `ProcessingSnapshot` from the resulting ordered
numeric IDs. With no active table, it builds a `GLOBAL` snapshot containing all
numeric forwarder IDs, including IDs assigned to unnamed legacy destinations.

`ProcessingSnapshot` is the immutable processor view for that frame. It
contains only the routing generation, deduplication mode, and resolved numeric
target tuple; it contains no `RoutingTable`, name mapping, transport, queue,
`Future`, or asyncio object and is not itself the compiled routing program.
The processing-capacity permit is released when the serial processor stage
dequeues the work item, before `process()` begins. Processing-queue depth thus
excludes the active processor call, and later work can already be admitted and
bound while an earlier non-empty batch waits for egress completion.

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

One `main()` invocation constructs one long-lived
`PythonDataPlaneProcessor`, and exactly one serial processor stage consumes it.
There is no import-time global production processor. The instance owns its
assembler, deduplicator, `SourceState`, processing configuration and helpers,
multipart output TAG `s`, `c`, and `g` contexts keyed by `AssemblyKey`, and
processor metrics. The assembler separately owns multipart fragment groups.
The processor consumes every discarded key before observing metadata on the
current arrival, preventing a new generation from inheriting stale context.

The processor does not own ingress queues, asyncio tasks, network sockets,
forwarders, mutable routing-state replacement, coordinator or worker
processes, IPC, or native bindings. Fan-in processing admission owns snapshot
acquisition and work-item binding; the processor stage owns serialized
invocation; the egress stage owns asynchronous dispatch; `Forwarder` owns UDP
destinations and transports.

The processor also exposes a synchronous `reset()` lifecycle. It clears
retained assembler, deduplication, source, and multipart-context state in a
defined order and returns an immutable report. Reset is fail-fast and
non-transactional; earlier successful steps are not rolled back if a later
owner fails. It retains configuration and cumulative processor metrics. The
current control protocol and `aismixerctl` do not expose reset, routing changes
do not invoke it, and normal shutdown does not turn it into an operator-visible
reset operation. See [State, Lifecycle, and Limits](State-Lifecycle-and-Limits)
and the canonical
[behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md)
for the exact order.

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
non-empty batch crosses a private processor-to-egress envelope through an
egress queue with capacity one batch. The processor stage waits on the
envelope's runtime completion `Future` before beginning the next admitted work
item. Later work may already be admitted and carry a fixed snapshot. Neither
the envelope nor its `Future` is part of `OutputBatch`. Empty targets have
different `GLOBAL` and `PER_TARGET` semantics; see
[Empty-target semantics](Data-Plane#empty-target-semantics) for the
architectural distinction and the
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
an in-process ordering barrier. Completion means every awaited local send for
the batch returned; it is not an ingress acknowledgement or evidence of remote
UDP receipt. The current implementation provides no restart, retry, rollback,
replay, transaction, or delivery guarantee.

### 7. Supervise the process-local runtime

One supervisor owns every essential top-level task: the plain UDP producers,
UDPSEC producers, ingress fan-in, processor stage, egress stage, the sparse
runtime statistics heartbeat, and, when UDPSEC is configured, one secure-state
maintenance task that expires idle UDPSEC state even without traffic. The first
real failure propagates; unexpected normal return or internal cancellation
becomes a role-named runtime failure. External cancellation is re-raised as
`CancelledError`. In all cases, siblings are cancelled and awaited and their
outcomes are retrieved.

Tasks are created from lazy, role-named specifications. Partial task-creation
failure cleans already-created tasks and closes the rejected coroutine.
A recoverable per-peer `ConnectionResetError` or `ConnectionRefusedError` on a
UDP or UDPSEC receive (typically an ICMP signal) is logged and ignored; any
other socket error propagates to supervision. On normal shutdown each live
UDPSEC session is sent one best-effort encrypted close, and UDPSEC closes its
owned socket after bind failure, runtime failure, or cancellation.

This is single-process asyncio task supervision. It is fail-fast: cancel
siblings, await and retrieve their outcomes, then propagate the primary
failure. It does not provide task restart, coordinator/worker supervision,
cross-process supervision, worker restart policy, automatic service restart,
delivery retry, replay, or durable recovery. A systemd unit may independently
restart the whole service according to its own policy; that is not part of the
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
    +-- routing methods -> candidate validation -> RoutingState
    |
    `-- runtime.statistics* -> RuntimeStatisticsProvider
```

The current protocol supports:

| Method | Effect |
|---|---|
| `routing.status` | Reads the current generation and compact routing summary. |
| `routing.replace` | Validates and atomically installs a complete candidate routing section. |
| `routing.disable` | Installs a snapshot with no table, returning the process to legacy broadcast behavior. |
| `runtime.statistics` | Reads aggregate queue, processor, and egress-operation statistics. |
| `runtime.statistics.inputs` | Reads detailed input traffic, with optional exact input-name filtering. |
| `runtime.statistics.outputs` | Reads detailed per-target output traffic, with optional exact numeric-ID or name filtering. |

`expected_generation` provides optimistic stale-update protection. An invalid candidate or stale generation leaves the active snapshot unchanged.

The control plane:

- does not rewrite `config.yaml`;
- does not create or remove ingress or egress adapters;
- does not persist or distribute routing state;
- exposes pull-based, process-local, non-durable statistics without resetting
  their counters;
- has no application-level control token; and
- currently relies on filesystem ownership, group, and mode for authorization.

See the [Routing Engine](Routing-Engine),
[Runtime Routing Control](Runtime-Routing-Control), and
[Runtime Observability](Runtime-Observability).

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
