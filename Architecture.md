# Architecture Overview

AISMixer currently runs as one long-lived Python service process. The data plane is continuous; the local routing control plane is optional and disabled unless explicitly configured.

Coordinator, ingress-worker, and egress-worker processes, IPC state distribution, and native processing are future directions rather than current runtime components.

## Runtime map

```text
plain UDP listener                 UDPSEC listener
        |                                |
        |                       authentication/decryption
        +---------------+----------------+
                        |
                   IngressEvent
                        |
              accepted-string boundary
                        |
            one immutable routing snapshot
                        |
              NMEA and TAG extraction
                        |
                multipart assembler
                        |
       forwarding-owned TAG s / c / g context
                        |
          global or target-scoped deduplication
                        |
               outbound TAG construction
                        |
                 UDP forwarders

aismixerctl -> Unix socket -> control protocol -> RoutingState
```

## Major components

| Component | Responsibility |
|---|---|
| `aismixer.py` | Loads configuration, starts ingress and forwarding tasks, owns normal runtime wiring, runs the data-plane loop, and starts the optional control service. |
| `nmea_sproxy` | Station-side process that maps one local UDP or serial input to one configured UDPSEC or explicit plain UDP output. |
| `aismixerctl.py` | CLI client for the local routing-control socket. It sends control requests; it does not compile or install routes itself. |
| `assembler.py` | Owns multipart NMEA fragment groups, lifecycle outcomes, limits, and assembler statistics. |
| `dedup.py` | Owns the process-local duplicate cache and global or explicit target scopes. |
| `meta_cleaner.py` | Extracts supported AIS NMEA sentences and identifies an immediately preceding TAG block. |
| `meta_writer.py` | Constructs outbound NMEA TAG blocks and their checksums. |
| `core/routing.py` | Compiles logical zones and ordered routes into an immutable `RoutingTable`. |
| `core/routing_state.py` | Owns the current process-local routing snapshot and generation. |
| `core/routing_control.py` | Validates a complete candidate and atomically replaces or disables routing state. |
| `core/routing_control_protocol.py` | Implements the versioned JSON request/response methods and errors. |
| `core/routing_control_unix.py` | Provides POSIX Unix-domain NDJSON framing and socket lifecycle. |
| `forwarder.py` | Owns UDP destinations, named `target_id` values, socket creation, broadcast, and targeted sends. |
| `aismixer_secure.py` | Implements UDPSEC server-side authentication, session derivation, authenticated decryption, replay/session/nonce state, and secure ingress events. |

## Data plane

### 1. Receive and identify ingress

A plain UDP or UDPSEC adapter creates an `IngressEvent`. It carries an internal routing `source_id`, an optional alias candidate for emitted TAG `s`, a remote IP where available, an assembler identity, and `raw_line`.

Plain UDP and UDPSEC do not use identical identities:

| Concern | Plain UDP | UDPSEC |
|---|---|---|
| Routing `source_id` | Configured input ID, mapped alias, or remote IP, prefixed with `udp:` | Authenticated station ID, prefixed with `udpsec:` |
| Runtime assembler identity | Observed peer IP and port | Observed peer IP and port |
| TAG `s` candidate | Configured input ID, alias map, ingress TAG, or remote IP according to policy | Listener alias or authenticated station ID according to policy |

Changing a source port can therefore create a new assembler identity even when routing identity is unchanged.

### 2. Enforce the event boundary

`raw_line` enters processing only when `isinstance(raw_line, str)` is true. A non-string value is rejected before routing, extraction, assembly, or deduplication. The consumer continues with later events.

### 3. Capture routing once

When a `RoutingState` is present, the loop captures one immutable snapshot for the accepted string event. If its table is active, `source_id` is matched once. Every supported sentence extracted from that event reuses the same table and match result.

No state object, or a snapshot whose table is `None`, selects legacy broadcast behavior. A concurrent control update affects the next accepted string event, not the event already in progress.

### 4. Extract and assemble

The extractor finds supported `!AIVDM` and `!AIVDO` sentences in input order. It recognizes checksum-field syntax but does not recompute the NMEA checksum. A TAG block belongs to a sentence only when its closing backslash immediately precedes that sentence.

Single-sentence input uses the assembler's state-free fast path. Multipart fragments enter a group keyed by assembler identity plus NMEA sequential ID, channel, and declared total.

### 5. Resolve forwarding metadata

The assembler owns fragment state, not output metadata. The forwarding loop owns multipart TAG `s`, `c`, and `g` contexts keyed by `AssemblyKey`. It consumes every key reported as discarded before observing metadata on the current arrival, preventing a new generation from inheriting stale context.

### 6. Deduplicate and deliver

A single message is deduplicated by its exact extracted sentence. A completed multipart message is decided once using its ordered tuple of exact sentences.

- Legacy mode uses one global scope and sends accepted output to all configured UDP forwarders.
- Routing mode uses one independent scope per matched `target_id` and sends only to named targets.

Multipart fragments are emitted sequentially. Delivery is not transactional; a later send failure does not roll back fragments already sent.

See [Processing and Routing Model](Data-Plane), [Multipart NMEA Assembly](Multipart-NMEA-Assembly), [TAG Handling](TAG-Handling), and [Deduplication](Deduplication).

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
- The assembler does not own forwarding TAG `s`, `c`, or `g` context.
- Routing `source_id` is internal and remains separate from emitted TAG `s`.
- UDPSEC station identity is cryptographic transport identity; TAG metadata and plain UDP source IP are not.
- Routing updates can select only named UDP targets already present in the running process.
- Runtime state is process-local and non-durable. Restart reconstructs it from startup configuration and new traffic.

The comparative ownership model is documented in [State, Lifecycle, and Limits](State-Lifecycle-and-Limits). Exact observable edge cases remain normative in the [behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md).
