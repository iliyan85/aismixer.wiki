# AISMixer

AISMixer is an open-source ecosystem for AIS NMEA 0183 stream processing,
routing, secure transport, and operational tooling. Its current runtime
components are:

- `aismixer` - mixer/router and data-plane service;
- `nmea_sproxy` - station-side proxy; and
- `aismixerctl` - local operator CLI.

## Architecture at a glance

```text
UDP / UDPSEC producers
          |
private bounded ingress queues
     1024 items per input
          |
     ingress fan-in
          |
bounded processing admission
        1024 items
          |
ProcessingWorkItem(IngressFrame, ProcessingSnapshot)
          |
one PythonDataPlaneProcessor
          |
      OutputBatch
     /             \
empty             non-empty
  |                   |
local completion      |
                      |
 bounded egress handoff
        1 batch
          |
 sequential UDP egress
```

The built-in UDP and UDPSEC producers enqueue immutable `IngressFrame` objects
into private bounded queues. Fan-in waits for shared processing capacity and
only then binds the exact frame to an immutable, target-only
`ProcessingSnapshot`. A frame still waiting for capacity can therefore observe
a newer routing generation; an admitted work item's generation and numeric
target IDs remain fixed. Full `aismixer` stage queues wait and apply
process-local backpressure rather than dropping their queued items.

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
for the cumulative representation through Worker Readiness architecture.

The current data plane runs in one Python process. An optional POSIX
Unix-domain control socket lets `aismixerctl` inspect, replace, or disable the
active routing snapshot and read process-local runtime statistics without
changing the startup configuration file.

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
- Read-only aggregate, per-input, and per-output runtime statistics.
- One-shot and interactive `aismixerctl` operation.
- UDP egress, ingress allow-lists, and optional outbound source-address binding.
- `nmea_sproxy` relations from one local UDP or serial input to one UDPSEC or explicitly trusted plain UDP output.
- Signed OpenWrt 25.12 `x86_64` and `mips_24kc` APK v3 packages with procd
  integration for the `aismixer` and singleton `nmea_sproxy` services.
- A synchronous `DataPlaneProcessor` contract with immutable target-only
  snapshots and ordered `OutputBatch` results.
- Compiled numeric target-only routing with process-local dense egress IDs.
- Exact immutable output bytes and unified numeric egress through
  `Forwarder.send_to_ids()`.
- Explicit ingress fan-in, processor, and egress runtime stages.
- Completed Worker Readiness: bounded ingress, processing-admission, and
  egress handoffs with observable process-local backpressure.
- One explicitly owned processor instance per `main()` runtime, with a
  synchronous reset boundary that is not an `aismixerctl` command.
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
process-local. Restart loses those mutable states, runtime routing changes, and
runtime metric counters; none is durable or shared between processes.

Campaign F completed Worker Readiness within the current Python,
single-process architecture. It established bounded and observable in-process
boundaries that can later become worker boundaries; it did not introduce
worker processes.

No coordinator, ingress-worker, processor-worker, or egress-worker processes,
multiprocessing, IPC, cross-process supervision, distributed metrics, native
processing, bindings, or ABI exist. Those process-separation and
native-implementation tracks,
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
- [OpenWrt Deployment](OpenWrt-Deployment)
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
- [Runtime Observability](Runtime-Observability)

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
