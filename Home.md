# AISMixer

AISMixer is a Python service for receiving, normalizing, deduplicating, tagging, routing, and forwarding AIS NMEA 0183 streams.

**Normalize · Deduplicate · Tag · Route · Forward**

It accepts direct plain UDP input and authenticated UDPSEC station input and builds an internal `IngressEvent`. For an accepted string event, it captures one routing snapshot when routing state is present, extracts `!AIVDM` and `!AIVDO` sentences, assembles multipart messages, suppresses near-real-time duplicates, writes controlled NMEA TAG metadata, and forwards accepted output to UDP destinations.

## Compact Architecture

```text
plain UDP inputs       UDPSEC station inputs
       |                      |
       +----------+-----------+
                  |
             IngressEvent
                  |
       accepted-string boundary
                  |
        immutable routing snapshot
                  |
       NMEA extraction and TAG read
                  |
        multipart assembly and dedup
                  |
          TAG output and UDP egress

optional local Unix control socket
                  |
             aismixerctl
```

The data plane is implemented as a single running Python process. The optional control plane is local, Unix-domain, newline-delimited JSON and is disabled unless explicitly configured.

## Tested processing contract

Python is the tested reference implementation. The contract covers ingress boundaries, multipart assembly, TAG ownership, deduplication, and routing snapshots; see the explanatory [Behavioural Contract](Behavioural-Contract) Wiki page and the [Normative contract in the main repository](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md).

## Start Here

- [Quick Start](Quick-Start) for repository and installed workflows.
- [Architecture](Architecture) for the current process model and data/control plane boundaries.
- [Configuration](Configuration) for the main configuration surface.
- [Inputs and Outputs](Inputs-and-Outputs) for direct AISMixer adapters.
- [Routing Engine](Routing-Engine) for legacy broadcast mode, routing mode, identities, zones, and routes.
- [Runtime Routing Control](Runtime-Routing-Control) for `aismixerctl` and the Unix control socket.
- [Network Endpoint Controls](Network-Endpoint-Controls) for `allow_from` and `source_ip`.
- [Secure UDP and nmea_sproxy](Secure-UDP-and-nmea-sproxy) for station-side proxy deployments.
- [Installation and Operations](Installation-and-Operations) for system layout and lifecycle scripts.
- [Roadmap](Roadmap) for implemented baseline versus planned work.

## Implemented And Planned

Implemented capabilities include direct `!AIVDM` and `!AIVDO` processing, direct UDP ingress, direct UDPSEC ingress, `nmea_sproxy` serial input, `nmea_sproxy` UDPSEC and trusted plain UDP output, static logical routing, runtime routing replacement/disable/status, logical zones, target-scoped deduplication, endpoint ACLs, outbound source-address binding, repository-managed systemd units, `RuntimeDirectory=aismixer`, and a globally installed `aismixerctl` wrapper in the installed AISMixer workflow.

Planned or not implemented capabilities include a dedicated AISMixer service user/group, persistent runtime routing state, configuration watching or reload, dynamic adapter lifecycle, multiprocessing coordinator and workers, IPC routing synchronization, P2P routing exchange, Docker support, additional egress adapters, spoof/anomaly detection, and long-term AIS storage or analytics.

## External Links

- [Main repository](https://github.com/iliyan85/aismixer)
- [Examples](https://github.com/iliyan85/aismixer/tree/main/examples)
- [Public website](https://aismixer.net/)
