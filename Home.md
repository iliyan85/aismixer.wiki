# AISMixer Wiki

AISMixer combines AIS NMEA 0183 data from many receivers into clean logical
streams. Its service, `aismixer`, receives AIS sentences over plain UDP and
over UDPSEC, the project's authenticated and encrypted UDP transport;
reassembles multipart messages; removes near-real-time duplicates; manages NMEA
TAG metadata; and forwards the result to configured UDP destinations, either to
all of them or through logical routes. Stations use `nmea_sproxy` to send one
local UDP or serial receiver feed to the mixer, and `aismixerctl` is the local
operator CLI.

## Current status

| Item | Status |
| --- | --- |
| Latest tagged release | **[v0.3.0](https://github.com/iliyan85/aismixer/releases/tag/v0.3.0)**, with UDPSECv2 session continuity: session locator, key-epoch refresh, authenticated path migration, liveness recovery |
| OpenWrt packages | **`0.3.0-r1`** for OpenWrt 25.12 (`x86_64`, `mips_24kc`), a package revision of the v0.3.0 source |
| UDPSEC compatibility | v0.3.0 and `0.3.0-r1` do not interoperate with v0.2.1 or `0.2.1-r4`; upgrade, and roll back, both ends of a relation together |

This Wiki describes v0.3.0 and its `0.3.0-r1` packages unless a page says
otherwise. Release lines, the compatibility matrix, and upgrade and rollback
advice are on [Release and Compatibility](Release-and-Compatibility). Session
continuity keeps sessions, not data: UDPSEC never buffers or resends NMEA. What
has been observed in the field, and what only in tests, is stated on
[Mobile Session Continuity](Mobile-Session-Continuity#evidence-boundary).

## How the documentation fits together

| Layer | Role |
| --- | --- |
| [Website](https://aismixer.net) | Concise public presentation |
| [README](https://github.com/iliyan85/aismixer/blob/main/README.md) | Canonical project and operator overview (English, Bulgarian, Romanian) |
| [`nmea_sproxy` guide](https://github.com/iliyan85/aismixer/blob/main/nmea_sproxy/README.md) | Canonical component operator guide |
| **This Wiki** | Deeper architecture, deployment, protocol, and troubleshooting topics |
| [Behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md) | Exact, tested, normative semantics |

If a Wiki page and the source or contract disagree, the source and contract win
and the Wiki is corrected.

## Where to start

- **First deployment:** [Quick Start](Quick-Start), then
  [Installation and Operations](Installation-and-Operations) or
  [OpenWrt Deployment](OpenWrt-Deployment).
- **Remote or mobile stations:** [Secure UDP and `nmea_sproxy`](Secure-UDP-and-nmea-sproxy),
  [UDPSECv2 Secure Transport](UDPSECv2), and
  [Mobile Session Continuity](Mobile-Session-Continuity).
- **Something is not working:** [Troubleshooting](Troubleshooting).
- **Security review:** [Security Model](Security-Model) and
  [Network Endpoint Controls](Network-Endpoint-Controls).
- **Contributors:** [Architecture Overview](Architecture) and
  [Behavioural Contract map](Behavioural-Contract).

## Topics

| Area | Pages |
| --- | --- |
| Deploy and operate | [Quick Start](Quick-Start) · [Installation and Operations](Installation-and-Operations) · [OpenWrt Deployment](OpenWrt-Deployment) · [Configuration](Configuration) · [Troubleshooting](Troubleshooting) · [Release and Compatibility](Release-and-Compatibility) |
| Secure transport and stations | [UDPSECv2 Secure Transport](UDPSECv2) · [Mobile Session Continuity](Mobile-Session-Continuity) · [Secure UDP and `nmea_sproxy`](Secure-UDP-and-nmea-sproxy) · [Security Model](Security-Model) · [Network Endpoint Controls](Network-Endpoint-Controls) |
| Processing | [Architecture Overview](Architecture) · [Processing and Routing Model](Data-Plane) · [Inputs and Outputs](Inputs-and-Outputs) · [Multipart NMEA Assembly](Multipart-NMEA-Assembly) · [TAG Handling](TAG-Handling) · [Deduplication](Deduplication) |
| Routing and control | [Routing Engine](Routing-Engine) · [Runtime Routing Control](Runtime-Routing-Control) · [Runtime Observability](Runtime-Observability) |
| Reference | [State, Lifecycle, and Limits](State-Lifecycle-and-Limits) · [Data Representation, Processor, and Runtime Boundary](Data-Representation-and-Processing-Boundary) · [Behavioural Contract map](Behavioural-Contract) · [Operational Boundaries](Known-Limitations) · [Testing and Compatibility](Testing-and-Compatibility) · [Glossary](Glossary) |
| Project | [Roadmap](Roadmap) · [Architecture Evolution](Architecture-Evolution) · [Native-Ready Reference Foundation](Native-Ready-Reference-Foundation) · [Community and Contact](Community-and-Contact) |

## Architecture in one paragraph

`aismixer` is one long-running Python process. UDP and UDPSEC listeners turn
accepted datagrams into immutable `IngressFrame` objects in bounded per-input
queues. A bounded admission step binds each frame to the current routing
snapshot, and one `PythonDataPlaneProcessor` scans, reassembles, applies TAG
policy, and deduplicates, returning an ordered `OutputBatch` of exact bytes
that a bounded egress stage sends over UDP. Full stages apply backpressure
instead of dropping queued work. Worker readiness is implemented inside this
one process; worker processes and a native processor are not. See
[Architecture Overview](Architecture).

## Implemented and not implemented

Implemented: plain UDP and UDPSEC ingress; `nmea_sproxy` UDP and serial/USB
input with UDPSEC or explicit plain-UDP output; multipart assembly; TAG `s`,
`c`, and `g` handling; global or per-target deduplication; logical routing;
runtime routing replacement and read-only statistics through `aismixerctl`;
Debian-family systemd and OpenWrt procd deployment.

Not implemented: worker processes, IPC, or a native processor; persistent or
hot-reloaded routing; remote authenticated control; non-UDP egress; geographic
or MMSI filtering; long-term storage or analytics; persistent or distributed
statistics; peer-to-peer routing exchange; buffering or retransmission of
NMEA; AIS spoof or anomaly detection. See
[Operational Boundaries](Known-Limitations) and [Roadmap](Roadmap).

## Project documents

- [Main repository](https://github.com/iliyan85/aismixer) and
  [releases](https://github.com/iliyan85/aismixer/releases)
- [Changelog](https://github.com/iliyan85/aismixer/blob/main/CHANGELOG.md)
- [Roadmap](https://github.com/iliyan85/aismixer/blob/main/ROADMAP.md)
- [Security policy](https://github.com/iliyan85/aismixer/blob/main/SECURITY.md)
- [Configuration examples](https://github.com/iliyan85/aismixer/tree/main/examples)
- [Public website](https://aismixer.net)
