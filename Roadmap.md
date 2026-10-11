# Roadmap

This page organizes the current direction for Wiki readers. The maintained source is the [main repository roadmap](https://github.com/iliyan85/aismixer/blob/main/ROADMAP.md); it is status-oriented and assigns no dates.

## Implemented baseline

The current Python service implements:

- plain UDP and authenticated ephemeral P-256 ECDHE UDPSEC ingress;
- supported `!AIVDM` and `!AIVDO` extraction;
- out-of-order multipart assembly;
- NMEA TAG `s`, `c`, and `g` handling;
- legacy global deduplication and broadcast forwarding;
- logical source-ID and operator-facing named UDP target routing;
- target-scoped deduplication in routing mode;
- logical zones with `include`, `union`, `intersection`, and `difference`;
- immutable process-local routing snapshots and generations;
- static routing plus opt-in runtime status, replace, and disable operations;
- a versioned JSON protocol, POSIX Unix-domain transport, and one-shot plus
  interactive `aismixerctl`;
- read-only aggregate, per-input, and per-output runtime statistics;
- endpoint allow-lists and optional outbound source-address binding;
- explicit process-local lifecycle semantics for deduplication, assembly,
  processor-owned multipart TAG context, and secure state;
- independent C2S/S2C UDPSEC traffic keys with encrypted sequence-zero
  pending-session confirmation, encrypted best-effort close, and no plaintext
  session control;
- hard-bounded UDPSEC handshake replay, pending-session, and active-session
  state, with DATA nonces retained for each key epoch's lifetime;
- since v0.3.0, also in the `0.3.0-r1` OpenWrt packages: UDPSECv2 session
  continuity with session locators, in-session key-epoch refresh,
  authenticated path migration, and liveness recovery (see [UDPSECv2](UDPSECv2)
  and [Mobile Session Continuity](Mobile-Session-Continuity), including its
  [evidence boundary](Mobile-Session-Continuity#evidence-boundary));
- repository-managed conventional-Linux systemd and lifecycle-script support,
  including named `nmea_sproxy@<name>` instances;
- signed OpenWrt 25.12 `x86_64` and `mips_24kc` APK packages (`0.3.0-r1`, a
  package revision of the v0.3.0 source) with procd integration for
  `aismixer` and for `nmea_sproxy` singleton and named relations. See
  [OpenWrt Deployment](OpenWrt-Deployment).

Campaign C completed the current data-representation foundation:

- immutable ingress frames;
- direct UDP and UDPSEC producer frames;
- one legacy `IngressEvent` compatibility adapter into the frame path;
- bytes-native sentence scanning;
- immutable half-open scanner spans;
- parse-once NMEA fragment and relevant TAG metadata; and
- production assembler integration through `feed_parsed_outcome()`.

Campaign D completed the current processor and runtime boundary:

- the synchronous `DataPlaneProcessor` contract with immutable
  `ProcessingSnapshot` and `ProcessorOutput` values;
- `PythonDataPlaneProcessor` as the sole production and behavioural Python
  reference processor;
- explicit ingress fan-in, processor, and egress stages;
- complete ordered processor-output batches;
- a process-local completion barrier that prevents later-frame processor
  runahead while a non-empty batch is being dispatched;
- sequential ordered egress; and
- process-local fail-fast supervision of plain UDP, UDPSEC, fan-in, processor,
  and egress tasks.

Campaign E completed the numeric and byte egress foundation:

- an immutable dense, zero-based numeric ID for every configured egress
  destination, including unnamed legacy destinations;
- complete numeric target-only routing compilation before installation;
- one target-only `ProcessingSnapshot` paired with each processed frame;
- exact immutable bytes on every `ProcessorOutput`;
- ordered `OutputBatch` processor results;
- explicit numeric target IDs on every output; and
- unified, sequential production dispatch through
  `Forwarder.send_to_ids()`.

The non-empty-batch completion barrier and sequential output and destination
ordering remain in force. Campaign E introduced no native implementation,
multiprocessing, IPC, coordinator, or worker process.

Campaign F completed Worker Readiness within the current process:

- private bounded ingress queues (1024 items per input), shared bounded
  processing admission (1024 items), and a one-batch egress handoff;
- wait-based backpressure at full `aismixer` stages;
- admission-time binding of one frame and immutable processing snapshot into a
  work item;
- one explicitly owned `PythonDataPlaneProcessor` with synchronous reset
  semantics;
- immutable pull-based queue, processor, egress-operation, input-traffic, and
  output-traffic statistics; and
- read-only runtime statistics plus the interactive `aismixerctl` shell.

This did not add coordinator or worker processes, multiprocessing, IPC,
cross-process supervision, distributed metrics, native bindings, or an ABI.

`nmea_sproxy` implements one local UDP or serial input to one UDPSEC or explicit plain UDP output. It is not a mixer or routing engine.

## Operational deployment hardening

The conventional-Linux installed baseline provisions `/run/aismixer` with
systemd and installs the global `/usr/local/bin/aismixerctl` wrapper. OpenWrt
uses its APK/procd layout and installs `/usr/bin/aismixerctl` as documented in
[OpenWrt Deployment](OpenWrt-Deployment).

Remaining direction includes:

- Define explicit service ownership and group access for the control socket.
- Verify Linux and Raspberry Pi operational behavior for installer, service,
  UDPSEC, and control-socket deployments.
- Aggregate resource-closer failures. A failing closer may currently mask the
  primary runtime exception or prevent a later closer from running.

## Later Process Architecture

Only a later process-architecture stage may introduce:

- a coordinator process;
- dedicated ingress, processor, and egress worker processes;
- cross-process lifecycle supervision and failure handling;
- IPC and routing-snapshot distribution;
- worker restart and recovery policy; and
- cross-process metrics aggregation.

None of these process components is current functionality.

## Routing-state operations

Possible work includes:

- optional persistence or controlled restoration;
- safe configuration reload or watch behavior;
- recent-snapshot rollback history; and
- richer visibility into routes, targets, generations, and control operations.

Runtime routing is currently process-local and non-persistent.

## Maritime security and data quality

Research directions include:

- AIS spoof and anomaly detection;
- receiver and feed-quality signals;
- deduplication feedback from edge nodes; and
- maritime-domain-awareness data pipelines.

These are research or planned directions. AISMixer does not currently perform spoof detection or produce an operational maritime picture.

## Later expansion

Ideas that remain unimplemented include:

- MQTT, AMQP, HTTP, or database egress;
- remote authenticated control transports;
- peer-to-peer routing exchange;
- dynamic ingress and egress adapter lifecycle;
- geographic, MMSI, vessel, or payload-aware filtering; and
- exported, persistent, or distributed monitoring and health reporting beyond
  the current process-local runtime statistics.

## Later Native Implementation

Campaigns C through F established the representation, synchronous processor,
numeric routing, output-byte, bounded runtime, and observable runtime
boundaries. A later native track may place another processor behind those
contracts and add differential-conformance execution.

No native processor is implemented. No native API, ABI, language, or binding
technology has been selected. The Python assembler still materializes sentence
strings even though processor output is exact immutable bytes. No benchmark,
profiling result, or performance claim exists until measured.

This work remains deferred and carries no dates. The Python implementation and
its synchronous processor contract remain the behavioural reference. The
current contract is a comparison surface; no native implementation is
available to run against it. The separate
[Native-Ready Reference Foundation](Native-Ready-Reference-Foundation)
explains how its tested behavior could support future differential conformance
without claiming an implementation, interface, schedule, or performance
result.

See [Architecture Evolution](Architecture-Evolution) for Campaign A through F
history and [Operational Boundaries](Known-Limitations) for the current
non-goals.
