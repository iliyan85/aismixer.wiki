# Operational Boundaries

This page distinguishes implemented behavior from opt-in behavior, programmatic reference-state options, and future work. These boundaries describe the current implementation; they are not promises that every item will be added.

## Status map

| Area | Status | Current boundary |
|---|---|---|
| `aismixer` ingress | Implemented | Plain UDP and authenticated UDPSEC |
| `aismixer` egress | Implemented | UDP only |
| Data representation | Implemented | Immutable `IngressFrame`, bytes-native scanning, parse-once `ParsedSentence`, string-based Python assembly, and exact immutable processor-output bytes |
| Synchronous processor boundary | Implemented | `DataPlaneProcessor.process(frame, snapshot)` returns one ordered `OutputBatch`; `PythonDataPlaneProcessor` is the sole production/reference processor |
| Runtime stages | Implemented | Single-process bounded ingress, processing admission, and one-batch egress handoff; sequential numeric egress through `send_to_ids()` with a completion barrier |
| Runtime task supervision | Implemented | Process-local fail-fast supervision of essential UDP, UDPSEC, fan-in, processor, and egress tasks |
| Logical routing | Implemented | Operator-facing named UDP targets; compiled dense numeric target IDs in the production path |
| Runtime control | Implemented, opt-in | POSIX Unix-domain socket for routing operations and read-only runtime statistics |
| `aismixerctl` | Implemented | One-shot JSON-oriented operation and an interactive routing/statistics shell |
| Runtime observability | Implemented | Immutable pull-based queue, processor, egress-operation, input-traffic, and output-traffic snapshots; process-local and non-durable |
| Dedup `max_entries` | Python state-object option | Default and service wiring are `None`; not a YAML setting |
| Assembly fragment/group limits | Python state-object options | Defaults and service wiring are `None`; not YAML settings |
| Secure replay, session, key-epoch, path, and nonce-ledger limits | Implemented hard bounds | Separate code defaults; process-local and not YAML tuning keys |
| UDPSECv2 session continuity | Implemented; released in v0.3.0 and the OpenWrt `0.3.0-r1` packages | Session locator, key-epoch refresh, authenticated path migration, liveness recovery; not in v0.2.1 or the `0.2.1-r4` packages, which do not interoperate with it |
| Worker Readiness | Implemented | Bounded queues/backpressure, processor-instance ownership and reset, admission-time snapshot handoff, runtime metrics, and operator statistics; no worker processes |
| Coordinator/workers and IPC | Later direction | No coordinator or dedicated ingress/processor/egress worker processes, cross-process supervision, or IPC |
| Native processor | Future possibility only | The Python-side processor contract exists; no native API, ABI, binding, or implementation exists |

## Data and processing

- `aismixer` does not provide long-term AIS storage.
- There is no analytics subsystem.
- There is no AIS semantic decoder in the processing contract.
- There is no geographic, MMSI, vessel-type, or payload-aware filtering.
- There is no spoof or anomaly detector.
- Extraction requires checksum-field syntax but does not validate NMEA checksum arithmetic.
- Blank multipart sequential IDs retain cross-transmission ambiguity within the live TTL window.
- TAG `g` part and total fields are not assembler identity and are not cross-validated against NMEA part and total.
- Single-sentence `c:0` uses server time while multipart `c:0` is preserved; this compatibility difference is intentional.
- Egress dispatches each complete `OutputBatch` sequentially in output order
  through `Forwarder.send_to_ids()`, and dispatches each output's numeric
  destinations sequentially. A send failure prevents later dispatches in that
  batch, but there is no retry, rollback, replay, transactional delivery, or
  network-delivery acknowledgement. Completed processor effects are retained,
  and no later frame is processed after processor or egress failure.

## State and capacity

All contract-relevant runtime state is in memory and process-local.

- `aismixer` runtime-stage queues are bounded by item count: 1024 items for each
  input, 1024 admitted processing work items, and one egress batch. Full stages
  wait; there is no `aismixer` stage-level drop-on-full policy.
- Private input queues isolate queued backlog capacity, not fairness. A fan-in
  reader may hold one frame outside queue depth while waiting for shared
  processing capacity.
- Queue backpressure does not make UDP reliable or queued work durable.
  Fail-fast termination does not replay admitted or queued work.
- The `nmea_sproxy` serial-input queue is a separate component with its own
  overflow policy; the `aismixer` stage-queue policy does not apply to it.
- Deduplication entries are not durable or shared. The running service constructs `Deduplicator()` with `max_entries=None`, so that state has no capacity bound through the current service wiring.
- Multipart assembly and processor-owned TAG context are not durable or shared. The running service constructs `AIVDMAssembler()` with `max_fragments_per_group=None` and `max_pending_groups=None`.
- Those three optional limits are constructor arguments for Python reference objects, not operator-configurable YAML keys.
- UDPSEC handshake replay records, pending and active sessions, key epochs,
  per-epoch DATA nonce ledgers, and migration paths are hard-bounded, but remain
  process-local and non-durable.
- Secure cleanup runs on allowed traffic and in one periodic maintenance task;
  no secure state survives a restart.
- UDPSEC frames that wait more than 20 seconds between admission and
  processing are refused before assembly.
- Restart discards secure state, pending multipart groups, deduplication
  history, `SourceState` entries, processor-owned multipart TAG context,
  runtime routing changes, and runtime metric counters.

See [State, Lifecycle, and Limits](State-Lifecycle-and-Limits), [UDPSECv2 Secure Transport](UDPSECv2), and [Security Model](Security-Model).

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
- There are no dedicated ingress, processor, or egress worker processes.
- There is no cross-process supervision or worker restart/recovery policy.
- There is no cross-process state sharing or IPC routing-snapshot distribution.
- There is no retained runtime routing rollback history.
- There is no distributed or peer-to-peer routing exchange.

After processing capacity becomes available, fan-in binds the exact
`IngressFrame` and one immutable target-only `ProcessingSnapshot` into a
`ProcessingWorkItem`. A source match against `frame.source_id` occurs through
the compiled numeric routing plan only when the captured table is active; the
processor receives the generation, deduplication mode, and resolved numeric
target IDs rather than the table. A frame waiting for processing capacity has
no captured routing state and may see an update. An admitted work item keeps
its bound snapshot.

## Control plane and authorization

- The implemented control transport is POSIX-only.
- It has no HTTP or TCP listener.
- Filesystem ownership, group, parent-directory permissions, and socket mode are the current authorization boundary.
- There is no application-level control authentication token.
- `expected_generation` prevents stale writes; it is not authentication.
- `aismixerctl` does not automatically retry a stale update.
- Runtime state is process-local, so controlling one process does not update another.
- Runtime statistics methods are read-only and do not reset counters or mutate
  routing or processor state. Routing operations do not implicitly pull or
  reset statistics.
- Statistics are current gauges and lifetime counters for in-memory component
  instances, not persistent history or a transactionally atomic global view.
- There is no push exporter, time-series store, rate calculation, remote
  monitoring service, or distributed metrics aggregation.

## Deployment

- The repository-managed `aismixer` systemd unit does not set `User=`, `Group=`, or `DynamicUser=`.
- A dedicated `aismixer` service account and explicit socket-group policy are not yet implemented.
- The installed system service therefore uses the system manager's default account unless the operator overrides the unit.
- `/run/aismixer` is temporary runtime-directory infrastructure, not persistent state.
- The systemd unit may restart the whole service according to its unit policy;
  that is separate from process-local asyncio task supervision.
- Resource closer failures are not yet aggregated. A failing closer may mask
  the primary runtime exception or prevent a later closer from running.
- Debug output is not a tamper-resistant audit trail and is not a substitute
  for the read-only runtime statistics interface.
- The project has not declared a formally supported stable release line; security fixes currently target `main`.

## Security and identity

- Plain UDP provides no cryptographic station authentication, confidentiality, integrity, or replay protection.
- UDP source IP, configured aliases, routing `source_id`, and TAG metadata must not be treated as cryptographic identity.
- UDPSEC authenticates configured transport peers and protects accepted packets
  in transit; it does not prove the semantic or physical truth of AIS payloads
  and does not detect AIS spoofing or anomalies.
- UDPSEC DATA replay protection lasts for each key epoch's usable lifetime and
  is bounded by a fixed per-epoch capacity of 100,000 nonces; exhausting the
  current epoch's ledger ends the session. Handshake replay records are kept
  for 60 seconds.
- UDP remains lossy even when UDPSEC is used; delivery, ordering, and
  retransmission are not guaranteed, and UDPSEC never buffers or replays NMEA.
  Sentences sent into an outage can be lost even when the session survives.
- A changed station address keeps a UDPSEC session only while the session is
  alive at both ends and the mixer has verified the new path; otherwise a fresh
  handshake follows. Live address-change migration is validated by project
  tests but not yet proven in a real roaming field event.
- The v0.2.1 line and the `0.2.1-r4` packages have no path migration or
  liveness recovery, and their UDPSEC wire format does not interoperate with
  v0.3.0 or the `0.3.0-r1` packages; upgrade and roll back both ends of a
  relation together.
- Later compromise of a long-term identity key does not by itself reconstruct
  completed session keys after old ephemeral private keys and raw shared
  secrets are gone. This forward-secrecy scope does not protect a compromised
  endpoint, material still resident in endpoint memory, or future sessions
  while an identity key is actively compromised.
- UDPSEC does not conceal peer IP addresses, packet timing, packet lengths, or
  the cleartext station ID in ClientHello.
- There is no unauthenticated session-control message. The former plaintext
  `NOSESSION` notice was replaced in v0.2.1 by an encrypted, best-effort close.
- Bounded state does not provide complete denial-of-service resistance.
- UDPSEC has no certificate system, PKI revocation, or algorithm agility.

## Native and performance non-claims

- The current runtime is Python.
- An explicit synchronous Python-side `DataPlaneProcessor` contract and the
  sole production/reference `PythonDataPlaneProcessor` now exist.
- No native processor exists.
- No native API or ABI, C or C++ API, or binding technology is defined.
- Campaigns C through F established representation, processing, and
  worker-ready runtime boundaries, not a benchmark, throughput, latency,
  memory, or other performance claim.
- Scanning is bytes-native, but the Python assembler materializes and stores
  sentence strings. Each `ProcessorOutput.message` is exact immutable bytes.
- End-to-end zero-copy processing is not claimed.

See [Native-Ready Reference Foundation](Native-Ready-Reference-Foundation).

## Future direction

Worker Readiness is implemented, but it remains entirely in-process. Future process architecture may add a coordinator, dedicated
ingress, processor, and egress workers, IPC, cross-process supervision,
restart/recovery policy, and metrics aggregation. None exists today. A later
native track may add a processor and bindings behind the current contract; no
native API, ABI, or implementation exists.

The [Roadmap](https://github.com/iliyan85/aismixer/blob/main/ROADMAP.md)
separates the implemented preparation from later process architecture, later
native implementation, routing-state operations, exported or persistent
observability, additional adapters, and maritime security or data-quality
research. It assigns no dates and does not make those items current
functionality.
