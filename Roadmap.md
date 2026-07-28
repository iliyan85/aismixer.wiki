# Roadmap

This page organizes the current direction for Wiki readers. The maintained source is the [main repository roadmap](https://github.com/iliyan85/aismixer/blob/main/ROADMAP.md); it is status-oriented and assigns no dates.

## Implemented baseline

The current Python service implements:

- plain UDP and authenticated ephemeral P-256 ECDHE UDPSEC ingress;
- supported `!AIVDM` and `!AIVDO` extraction;
- out-of-order multipart assembly;
- NMEA TAG `s`, `c`, and `g` handling;
- legacy global deduplication and broadcast forwarding;
- logical `source_id` and named UDP `target_id` routing;
- target-scoped deduplication in routing mode;
- logical zones with `include`, `union`, `intersection`, and `difference`;
- immutable process-local routing snapshots and generations;
- static routing plus opt-in runtime status, replace, and disable operations;
- a versioned JSON protocol, POSIX Unix-domain transport, and `aismixerctl`;
- endpoint allow-lists and optional outbound source-address binding;
- explicit process-local lifecycle semantics for deduplication, assembly,
  processor-owned multipart TAG context, and secure state;
- independent C2S/S2C UDPSEC traffic keys with encrypted sequence-zero
  pending-session confirmation;
- hard-bounded UDPSEC handshake replay, pending-session, active-session, and
  private per-session nonce state; and
- repository-managed systemd and lifecycle-script support.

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
- `PythonDataPlaneProcessor` as the sole production and normative Python
  reference processor;
- explicit ingress fan-in, processor, and egress stages;
- complete ordered processor-output batches;
- a process-local completion barrier that prevents later-frame processor
  runahead while a non-empty batch is being dispatched;
- sequential ordered egress; and
- process-local fail-fast supervision of plain UDP, UDPSEC, fan-in, processor,
  and egress tasks.

`nmea_sproxy` implements one local UDP or serial input to one UDPSEC or explicit plain UDP output. It is not a mixer or routing engine.

## Operational deployment hardening

The installed baseline provisions `/run/aismixer` with systemd and installs the global `aismixerctl` wrapper.

Remaining direction includes:

- Define explicit service ownership and socket-group access.
- Verify Linux and Raspberry Pi operational behavior.
- Strengthen operational guidance around keys, permissions, and control access.
- Resource closer failures are not yet aggregated. A failing closer may mask
  the primary runtime exception or prevent a later closer from running.

## Staged process architecture

Already implemented in the current single service process:

- explicit ingress fan-in, processor, and egress stage ownership;
- the processor-to-egress completion barrier; and
- process-local fail-fast task supervision.

Still-future staged work includes:

- a coordinator process;
- dedicated ingress and egress worker processes;
- cross-process lifecycle supervision and failure handling;
- IPC and routing-snapshot distribution; and
- worker restart and recovery policy.

The intended approach is incremental. A complete multi-process rewrite is not current functionality.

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
- richer monitoring, metrics, and health reporting.

## Deferred native and adapter work

Campaigns C and D established the representation and synchronous Python
processor boundaries. The following work remains deferred:

- a native implementation, native API or ABI, or C/C++ bindings;
- a second implementation and differential native execution;
- bytes-native assembler or output state;
- benchmarks, profiling, or performance claims;
- multiprocessing, coordinator, or worker-process ownership and IPC; or
- a broader ingress and egress adapter architecture.

These items remain deferred and carry no dates. The Python implementation
and its synchronous processor contract remain the behavioural reference. The
current contract is a comparison surface; no native implementation is
currently available to run against it. The separate
[Native-Ready Reference Foundation](Native-Ready-Reference-Foundation)
explains how its tested behavior could support future differential conformance
without claiming an implementation, interface, schedule, or performance
result.

See [Architecture Evolution](Architecture-Evolution) for Campaign A through D
history and [Operational Boundaries](Known-Limitations) for the current
non-goals.
