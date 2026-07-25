# Operational Boundaries

This page distinguishes implemented behavior from opt-in behavior, programmatic reference-state options, and future work. These boundaries describe the current implementation; they are not promises that every item will be added.

## Status map

| Area | Status | Current boundary |
|---|---|---|
| AISMixer ingress | Implemented | Plain UDP and authenticated UDPSEC |
| AISMixer egress | Implemented | UDP only |
| Data representation | Implemented | Immutable `IngressFrame`, bytes-native scanning, parse-once `ParsedSentence`; Python assembly and output remain string-based |
| Logical routing | Implemented | Static configuration; named UDP targets |
| Runtime routing control | Implemented, opt-in | POSIX Unix-domain socket only |
| Dedup `max_entries` | Python state-object option | Default and service wiring are `None`; not a YAML setting |
| Assembly fragment/group limits | Python state-object options | Defaults and service wiring are `None`; not YAML settings |
| Secure replay/session/nonce limits | Implemented hard bounds | Code defaults; process-local and not YAML tuning keys |
| Coordinator/workers and IPC | Planned direction | Not implemented |
| Native processor | Future possibility only | Not implemented or committed by the roadmap |

## Data and processing

- AISMixer does not provide long-term AIS storage.
- There is no analytics subsystem.
- There is no AIS semantic decoder in the processing contract.
- There is no geographic, MMSI, vessel-type, or payload-aware filtering.
- There is no spoof or anomaly detector.
- Extraction requires checksum-field syntax but does not validate NMEA checksum arithmetic.
- Blank multipart sequential IDs retain cross-transmission ambiguity within the live TTL window.
- TAG `g` part and total fields are not assembler identity and are not cross-validated against NMEA part and total.
- Single-sentence `c:0` uses server time while multipart `c:0` is preserved; this compatibility difference is intentional.
- Multipart and target sends are sequential, without transactional rollback after partial delivery.

## State and capacity

All contract-relevant runtime state is in memory and process-local.

- Deduplication entries are not durable or shared. The running service constructs `Deduplicator()` with `max_entries=None`, so that state has no capacity bound through the current service wiring.
- Multipart assembly and forwarding-owned TAG context are not durable or shared. The running service constructs `AIVDMAssembler()` with `max_fragments_per_group=None` and `max_pending_groups=None`.
- Those three optional limits are constructor arguments for Python reference objects, not operator-configurable YAML keys.
- UDPSEC handshake replay, session, and nonce records are hard-bounded, but they remain process-local and non-durable.
- Secure cleanup is traffic-driven; there is no background cleanup timer.
- Restart discards secure state, pending multipart groups, deduplication history, forwarding metadata context, and runtime routing changes.

See [State, Lifecycle, and Limits](State-Lifecycle-and-Limits) and [UDPSEC Security and State](Security-Model).

## Routing and process architecture

- Runtime routing state and generations are not persisted.
- Runtime updates do not rewrite `config.yaml`.
- There is no automatic configuration watch or safe reload.
- Runtime routing cannot create or remove ingress listeners or egress adapters.
- There is no multiprocessing coordinator.
- There are no dedicated ingress or egress worker processes.
- There is no cross-process state sharing or IPC routing-snapshot distribution.
- There is no retained runtime routing rollback history.
- There is no distributed or peer-to-peer routing exchange.

One accepted `IngressFrame`, direct or adapted from a valid legacy
`IngressEvent`, keeps one immutable routing decision. A source match against
`frame.source_id` occurs only when the captured table is active. A table update
applies to the next accepted frame, not the frame already in progress.

## Control plane and authorization

- The implemented control transport is POSIX-only.
- It has no HTTP or TCP listener.
- Filesystem ownership, group, parent-directory permissions, and socket mode are the current authorization boundary.
- There is no application-level control authentication token.
- `expected_generation` prevents stale writes; it is not authentication.
- `aismixerctl` does not automatically retry a stale update.
- Runtime state is process-local, so controlling one process does not update another.

## Deployment

- The repository-managed AISMixer systemd unit does not set `User=`, `Group=`, or `DynamicUser=`.
- A dedicated AISMixer service account and explicit socket-group policy are not yet implemented.
- The installed system service therefore uses the system manager's default account unless the operator overrides the unit.
- `/run/aismixer` is temporary runtime-directory infrastructure, not persistent state.
- Debug output is not a tamper-resistant audit trail or a metrics system.
- The project has not declared a formally supported stable release line; security fixes currently target `main`.

## Security and identity

- Plain UDP provides no cryptographic station authentication, confidentiality, integrity, or replay protection.
- UDP source IP, configured aliases, routing `source_id`, and TAG metadata must not be treated as cryptographic identity.
- UDPSEC authenticates configured transport peers and protects retained packets in transit; it does not prove the semantic or physical truth of AIS payloads.
- UDPSEC replay protection is bounded by the configured-in-code retention TTL and capacity, not indefinite history.
- UDP remains lossy even when UDPSEC is used.
- A changed UDPSEC client source address or port requires a new handshake; session migration is not implemented.

## Native and performance non-claims

- The current runtime is Python.
- No native processor exists.
- No stable processor API or ABI, C or C++ API, or binding technology is defined.
- Campaign C established a representation boundary, not a benchmark,
  throughput, latency, memory, or other performance claim.
- Scanning is bytes-native, but the Python assembler materializes and stores
  sentence strings and output remains string-based.
- End-to-end zero-copy processing is not claimed.

See [Native-Ready Reference Foundation](Native-Ready-Reference-Foundation).

## Future direction

The [Roadmap](https://github.com/iliyan85/aismixer/blob/main/ROADMAP.md) discusses staged process architecture, routing-state operations, richer observability, additional adapters, and maritime security or data-quality research. It assigns no dates and does not make those items current functionality.
