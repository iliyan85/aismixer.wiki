# Known Limitations

These limitations describe the current implementation and operating model. They are not automatically defects.

## Transport

- AISMixer direct egress is UDP-only.
- Plain UDP ingress has no built-in station authentication or encryption.
- UDP does not guarantee delivery.
- Unix-domain runtime control requires POSIX Unix-socket support.

## Routing And Control

- Runtime routing state is process-local.
- Runtime routing changes are non-persistent.
- There is no automatic config-file reload.
- There is no dynamic ingress or egress adapter creation.
- There is no multiprocessing coordinator.
- There is no IPC routing synchronization.
- There is no distributed or P2P routing exchange.
- There is no HTTP/TCP control API.
- There is no application-level control authentication token.
- There is no automatic stale-update retry in `aismixerctl`.

## Operations

- A dedicated AISMixer service user/group has not yet been introduced.
- Explicit control-socket group policy is operator-managed.
- `/run/aismixer` is temporary runtime state created by systemd only while the installed service is running.
- There is no persistent routing rollback history.
- Debug output is not a tamper-resistant audit trail.

## AIS Domain

- There is no geographic filtering.
- There is no MMSI or vessel-type filtering.
- There is no spoof or anomaly detection.
- There is no long-term AIS storage or analytics.
- AISMixer supplies stream-processing infrastructure; it is not itself a complete vessel-tracking or maritime-surveillance application.

See [Roadmap](Roadmap), [Architecture](Architecture), and [Runtime Routing Control](Runtime-Routing-Control).
