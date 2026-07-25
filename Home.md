# AISMixer

AISMixer is a Python service for receiving, normalizing, deduplicating, tagging, routing, and forwarding AIS NMEA 0183 streams.

## Architecture at a glance

```text
AIS receiver or application
        |
UDP / UDPSEC / nmea_sproxy
        |
immutable IngressFrame
        |
representation-agnostic mixer queue
        |
frame compatibility boundary
        |
bytes-native scanning and parse-once metadata
        |
parsed multipart assembly
        |
TAG metadata, deduplication, and captured routing result
        |
named UDP egress targets
```

The built-in UDP and UDPSEC producers now enqueue immutable `IngressFrame`
objects. Scanning is bytes-native, relevant fragment and TAG metadata is parsed
once, and `feed_parsed_outcome()` is the production assembler path. The Python
implementation remains the behavioural reference and still materializes
sentence strings for assembly and output.

See the
[Data Representation and Processing Boundary](Data-Representation-and-Processing-Boundary)
for the detailed Campaign C architecture.

The current data plane runs in one Python process. An optional POSIX
Unix-domain control socket lets `aismixerctl` inspect, replace, or disable the
active routing snapshot without changing the startup configuration file.

## Current capabilities

- Plain UDP and authenticated UDPSEC ingress.
- `!AIVDM` and `!AIVDO` extraction and out-of-order multipart assembly.
- Controlled NMEA TAG `s`, `c`, and `g` handling.
- Legacy global deduplication and broadcast forwarding.
- Logical `source_id`-to-`target_id` routing with target-scoped deduplication.
- Static routing plus opt-in runtime `routing.status`, `routing.replace`, and `routing.disable`.
- UDP egress, ingress allow-lists, and optional outbound source-address binding.
- `nmea_sproxy` relations from one local UDP or serial input to one UDPSEC or explicitly trusted plain UDP output.

## Implemented and future boundary

Python is both the current runtime and the normative behavioural reference. Observable processing semantics are documented and tested, but no native processor, native API, ABI, or binding exists.

Deduplication, multipart assembly, forwarding-owned metadata, secure replay/session/nonce state, and routing snapshots are process-local. Restart loses runtime routing changes and secure state; neither is durable or shared between processes.

Coordinator and worker processes, IPC state distribution, configuration reload, persistent runtime routing, additional egress adapters, spoof or anomaly detection, and long-term AIS storage or analytics remain future work. See [Operational Boundaries](Known-Limitations), [Native-Ready Reference Foundation](Native-Ready-Reference-Foundation), and [Roadmap](Roadmap).

## Explore the Wiki

### Getting started

- [Quick Start](Quick-Start)
- [Installation and Operations](Installation-and-Operations)
- [Configuration and Examples](Configuration)
- [Inputs and Outputs](Inputs-and-Outputs)

### Architecture and processing

- [Architecture Overview](Architecture)
- [Data Representation and Processing Boundary](Data-Representation-and-Processing-Boundary)
- [Processing and Routing Model](Data-Plane)
- [State, Lifecycle, and Limits](State-Lifecycle-and-Limits)
- [Multipart NMEA Assembly](Multipart-NMEA-Assembly)
- [TAG Handling](TAG-Handling)
- [Deduplication](Deduplication)
- [Routing Engine](Routing-Engine)
- [Runtime Routing Control](Runtime-Routing-Control)

### Security, status, and evolution

- [UDPSEC Security and State](Security-Model)
- [`nmea_sproxy` Operations](Secure-UDP-and-nmea-sproxy)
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
