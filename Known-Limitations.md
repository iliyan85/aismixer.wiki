# Operational Boundaries

This page distinguishes implemented behavior from opt-in behavior, programmatic reference-state options, and future work. These boundaries describe the current implementation; they are not promises that every item will be added.

## Status map

| Area | Status | Current boundary |
|---|---|---|
| AISMixer ingress | Implemented | Plain UDP and authenticated UDPSEC |
| AISMixer egress | Implemented | UDP only |
| Data representation | Implemented | Immutable `IngressFrame`, bytes-native scanning, parse-once `ParsedSentence`; Python assembly and output remain string-based |
| Synchronous processor boundary | Implemented | `DataPlaneProcessor.process(frame, snapshot)` returns one complete ordered `tuple[ProcessorOutput, ...]`; `PythonDataPlaneProcessor` is the sole production/reference processor |
| Runtime stages | Implemented | Single-process ingress fan-in, processor, and sequential egress stages with a completion barrier |
| Runtime task supervision | Implemented | Process-local fail-fast supervision of essential UDP, UDPSEC, fan-in, processor, and egress tasks |
| Logical routing | Implemented | Static configuration; named UDP targets |
| Runtime routing control | Implemented, opt-in | POSIX Unix-domain socket only |
| Dedup `max_entries` | Python state-object option | Default and service wiring are `None`; not a YAML setting |
| Assembly fragment/group limits | Python state-object options | Defaults and service wiring are `None`; not YAML settings |
| Secure replay/pending/active/nonce limits | Implemented hard bounds | Separate code defaults; process-local and not YAML tuning keys |
| Coordinator/workers and IPC | Planned direction | No coordinator or dedicated ingress/egress worker processes, cross-process supervision, or IPC |
| Native processor | Future possibility only | The Python-side processor contract exists; no native API, ABI, binding, or implementation exists |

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
- Egress sends each complete processor-output batch sequentially in tuple order.
  A send failure prevents later outputs in that batch, but there is no retry,
  rollback, replay, or transactional delivery. Completed processor effects are
  retained, and no later frame is processed after processor or egress failure.

## State and capacity

All contract-relevant runtime state is in memory and process-local.

- Deduplication entries are not durable or shared. The running service constructs `Deduplicator()` with `max_entries=None`, so that state has no capacity bound through the current service wiring.
- Multipart assembly and processor-owned TAG context are not durable or shared. The running service constructs `AIVDMAssembler()` with `max_fragments_per_group=None` and `max_pending_groups=None`.
- Those three optional limits are constructor arguments for Python reference objects, not operator-configurable YAML keys.
- UDPSEC handshake replay records, pending sessions, active sessions, and each
  session owner's private accepted-nonce records are hard-bounded, but remain
  process-local and non-durable.
- Secure cleanup is traffic-driven; there is no background cleanup timer.
- Restart discards secure state, pending multipart groups, deduplication history, processor-owned multipart TAG context, and runtime routing changes.

See [State, Lifecycle, and Limits](State-Lifecycle-and-Limits) and [UDPSEC Security and State](Security-Model).

## Routing and process architecture

- Runtime routing state and generations are not persisted.
- Runtime updates do not rewrite `config.yaml`.
- There is no automatic configuration watch or safe reload.
- Runtime routing cannot create or remove ingress listeners or egress adapters.
- Current ingress fan-in, processor, and egress stages are asyncio tasks in one
  service process, not worker processes.
- Their fail-fast supervisor cancels and awaits siblings after an essential
  task fails, returns unexpectedly, or is internally cancelled. External
  cancellation remains cancellation.
- This supervision supplies process-local termination and cleanup only. It
  provides no automatic task restart, delivery retry, or durable recovery.
- There is no multiprocessing coordinator.
- There are no dedicated ingress or egress worker processes.
- There is no cross-process supervision or worker restart/recovery policy.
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
- The systemd unit may restart the whole service according to its unit policy;
  that is separate from process-local asyncio task supervision.
- Resource closer failures are not yet aggregated. A failing closer may mask
  the primary runtime exception or prevent a later closer from running.
- Debug output is not a tamper-resistant audit trail or a metrics system.
- The project has not declared a formally supported stable release line; security fixes currently target `main`.

## Security and identity

- Plain UDP provides no cryptographic station authentication, confidentiality, integrity, or replay protection.
- UDP source IP, configured aliases, routing `source_id`, and TAG metadata must not be treated as cryptographic identity.
- UDPSEC authenticates configured transport peers and protects accepted packets
  in transit; it does not prove the semantic or physical truth of AIS payloads
  and does not detect AIS spoofing or anomalies.
- UDPSEC replay protection is bounded by the configured-in-code retention TTL and capacity, not indefinite history.
- UDP remains lossy even when UDPSEC is used; delivery, ordering, and
  retransmission are not guaranteed.
- A changed UDPSEC client source address or port requires a new handshake; session migration is not implemented.
- Later compromise of a long-term identity key does not by itself reconstruct
  completed session keys after old ephemeral private keys and raw shared
  secrets are gone. This forward-secrecy scope does not protect a compromised
  endpoint, material still resident in endpoint memory, or future sessions
  while an identity key is actively compromised.
- UDPSEC does not conceal peer IP addresses, packet timing, packet lengths, or
  the cleartext station ID in ClientHello.
- `NOSESSION` is an unauthenticated reconnect hint. It is not evidence of peer
  identity or session state.
- Bounded state does not provide complete denial-of-service resistance.
- UDPSEC has no certificate system, PKI revocation, or algorithm agility.

## Native and performance non-claims

- The current runtime is Python.
- An explicit synchronous Python-side `DataPlaneProcessor` contract and the
  sole production/reference `PythonDataPlaneProcessor` now exist.
- No native processor exists.
- No native API or ABI, C or C++ API, or binding technology is defined.
- Campaign C established a representation boundary, not a benchmark,
  throughput, latency, memory, or other performance claim.
- Scanning is bytes-native, but the Python assembler materializes and stores
  sentence strings and output remains string-based.
- End-to-end zero-copy processing is not claimed.

See [Native-Ready Reference Foundation](Native-Ready-Reference-Foundation).

## Future direction

The [Roadmap](https://github.com/iliyan85/aismixer/blob/main/ROADMAP.md) discusses staged process architecture, routing-state operations, richer observability, additional adapters, and maritime security or data-quality research. It assigns no dates and does not make those items current functionality.
