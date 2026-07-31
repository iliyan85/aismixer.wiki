# AISMixer

AISMixer is a Python service for receiving, normalizing, deduplicating, tagging, routing, and forwarding AIS NMEA 0183 streams.

## Architecture at a glance

```text
plain UDP producers   authenticated UDPSEC producers
         \                       /
          \                     /
        immutable IngressFrame objects
                    |
           ingress input queues
                    |
              ingress fan-in
                    |
           shared processor queue
                    |
             processor stage
       one target-only ProcessingSnapshot
                    |
       PythonDataPlaneProcessor.process()
                    |
          ordered OutputBatch
                    |
        private completion barrier
                    |
               egress stage
                    |
 sequential numeric egress via send_to_ids()
```

The built-in UDP and UDPSEC producers now enqueue immutable `IngressFrame`
objects. Ingress fan-in transports queue items unchanged. The processor stage
coerces compatibility input and creates one immutable, target-only
`ProcessingSnapshot` per accepted frame. That snapshot carries the routing
generation, deduplication mode, and already resolved numeric egress target IDs.
The stage calls the synchronous processor once. Scanning is bytes-native,
relevant fragment and TAG metadata is parsed once, and
`feed_parsed_outcome()` is the production assembler path.

UDPSEC uses authenticated ephemeral P-256 ECDHE. Each exchange derives
independent client-to-server and server-to-client AES-256-GCM keys, installs a
pending server session, and promotes it only after encrypted sequence-zero
confirmation. See [Secure UDP and nmea_sproxy](Secure-UDP-and-nmea-sproxy) for
the protocol, deployment, and security boundaries.

`PythonDataPlaneProcessor` is the sole production processor and the behavioural
Python reference implementation. It returns each frame's ordered `OutputBatch`
before asynchronous egress begins. Each `ProcessorOutput` contains the exact
immutable bytes for one fully formatted sentence and explicit ordered numeric
target IDs. The Python assembler still materializes sentence strings
internally, while output construction performs one UTF-8 encoding per emitted
sentence.

See the
[Data Representation, Processor, and Runtime Boundary](Data-Representation-and-Processing-Boundary)
for the cumulative Campaign C through Campaign E architecture.

The current data plane runs in one Python process. An optional POSIX
Unix-domain control socket lets `aismixerctl` inspect, replace, or disable the
active routing snapshot without changing the startup configuration file.

## Current capabilities

- Plain UDP and authenticated ephemeral P-256 ECDHE UDPSEC ingress with
  directional keys and confirmed pending-to-active promotion.
- Immutable bytes-native ingress through `IngressFrame`, with one legacy
  `IngressEvent` compatibility adapter.
- `!AIVDM` and `!AIVDO` extraction and out-of-order multipart assembly.
- Controlled NMEA TAG `s`, `c`, and `g` handling.
- Legacy global deduplication and broadcast forwarding.
- Logical source-ID-to-named-target routing with target-scoped deduplication.
- Static routing plus opt-in runtime `routing.status`, `routing.replace`, and `routing.disable`.
- UDP egress, ingress allow-lists, and optional outbound source-address binding.
- `nmea_sproxy` relations from one local UDP or serial input to one UDPSEC or explicitly trusted plain UDP output.
- A synchronous `DataPlaneProcessor` contract with immutable target-only
  snapshots and ordered `OutputBatch` results.
- Compiled numeric target-only routing with process-local dense egress IDs.
- Exact immutable output bytes and unified numeric egress through
  `Forwarder.send_to_ids()`.
- Explicit ingress fan-in, processor, and egress runtime stages.
- A completion barrier that prevents later-frame processor runahead while a
  non-empty `OutputBatch` is in egress.
- Process-local fail-fast supervision of every essential ingress and runtime-stage task.

## Implemented and future boundary

Python is the current runtime and behavioural reference implementation. The
canonical repository behavioural contract is normative for exact tested
semantics.
The stable Python-side processor contract is implemented, but no native
processor, native API, ABI, or binding exists.

Deduplication, multipart assembly, processor-owned multipart metadata, UDPSEC
replay/pending/active/private-nonce state, and routing snapshots are
process-local. Restart loses runtime routing changes and secure state; neither
is durable or shared between processes.

Campaign F is the next architectural campaign. It is worker readiness within
the current Python, single-process architecture: bounded queues and a
backpressure policy, explicit per-instance processor-state ownership,
lifecycle and reset semantics, routing-snapshot handoff semantics, and a
metrics interface or boundary.

Campaign F does not introduce coordinator, ingress-worker, or egress-worker
processes, multiprocessing, IPC, cross-process supervision, native processing,
bindings, or an ABI. Those process-separation and native-implementation tracks,
along with configuration reload, persistent runtime routing, additional egress
adapters, spoof or anomaly detection, and long-term AIS storage or analytics,
remain later work. See
[Operational Boundaries](Known-Limitations),
[Native-Ready Reference Foundation](Native-Ready-Reference-Foundation), and
[Roadmap](Roadmap).

## Explore the Wiki

### Getting started

- [Quick Start](Quick-Start)
- [Installation and Operations](Installation-and-Operations)
- [Configuration and Examples](Configuration)
- [Inputs and Outputs](Inputs-and-Outputs)

### Architecture and processing

- [Architecture Overview](Architecture)
- [Data Representation, Processor, and Runtime Boundary](Data-Representation-and-Processing-Boundary)
- [Processing and Routing Model](Data-Plane)
- [State, Lifecycle, and Limits](State-Lifecycle-and-Limits)
- [Multipart NMEA Assembly](Multipart-NMEA-Assembly)
- [TAG Handling](TAG-Handling)
- [Deduplication](Deduplication)
- [Routing Engine](Routing-Engine)
- [Runtime Routing Control](Runtime-Routing-Control)

### Security, status, and evolution

- [UDPSEC Security and State](Security-Model)
- [Secure UDP and `nmea_sproxy`](Secure-UDP-and-nmea-sproxy)
- [Operational Boundaries](Known-Limitations)
- [Native-Ready Reference Foundation](Native-Ready-Reference-Foundation)
- [Architecture Evolution](Architecture-Evolution)

## Project documents

- [Community and Contact](Community-and-Contact)
- [Main repository](https://github.com/iliyan85/aismixer)
- [Public website](https://aismixer.net)
- [Trilingual README](https://github.com/iliyan85/aismixer/blob/main/README.md)
- [Normative behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md)
- [Roadmap](https://github.com/iliyan85/aismixer/blob/main/ROADMAP.md)
- [Security policy](https://github.com/iliyan85/aismixer/blob/main/SECURITY.md)
- [`nmea_sproxy` operator guide](https://github.com/iliyan85/aismixer/blob/main/nmea_sproxy/README.md)
- [Configuration examples](https://github.com/iliyan85/aismixer/tree/main/examples)
