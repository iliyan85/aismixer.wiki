# Testing and Compatibility

The main repository test command is:

```bash
python -m pytest
```

Do not hardcode a suite count in current documentation or release notes; the suite changes over time. Historical closure counts belong only to a dated audit baseline.

## Tested areas

The current suite covers:

- direct `IngressFrame` production, legacy `IngressEvent` adaptation, explicit
  payload text modes, and recovery after rejected input;
- bytes-native VDM/VDO scanning, immutable half-open spans, and
  `ParsedSentence` parse-once metadata;
- capacity-safe processing admission, with one routing snapshot and, for an
  active table, one numeric `match_target_ids(frame.source_id)` result per
  admitted work item;
- production `feed_parsed_outcome()` assembly and compatibility with the
  legacy string `feed_outcome()` API;
- multipart ordering, duplicates, conflicts, expiry, limits, capacity, reset, and statistics;
- processor-owned multipart TAG `s`, `c`, and `g` behavior;
- global and target-scoped deduplication, limits, reset, and statistics;
- authenticated ephemeral P-256 ECDHE transcripts, strict wire validation,
  directional key derivation, pending confirmation, session locators and
  identity registries, per-epoch replay ledgers and exhaustion, graceful close,
  and bounded secure-state lifecycle;
- in-session key-epoch refresh, server path migration with bounded challenge
  retransmission, client path-migration proofs, client liveness recovery, and
  their composition, including lifecycle races and adversarial migration
  attempts;
- end-to-end mobile-path continuity that drives the real `nmea_sproxy`
  forwarding loop and the real `aismixer` secure listener together across a
  simulated NAT/CGNAT address change;
- UDPSEC field diagnostics (observed endpoint, path generation, migration log
  lines);
- source and target identities;
- logical routing, immutable snapshots and generations, complete numeric
  target-plan compilation, and target-only production matching;
- exact immutable processor-output bytes, ordered `OutputBatch` results, and
  unified production egress through `send_to_ids()`;
- bounded ingress, processing, and egress queues, backpressure, waiter
  accounting, and admission-time `ProcessingWorkItem` binding;
- processor-instance ownership, ordered reset, and processor metrics;
- runtime queue, processor, egress-operation, input-traffic, output-traffic,
  and aggregate statistics;
- runtime-control service, six-method protocol, Unix transport, client, and
  one-shot/interactive `aismixerctl`;
- endpoint ACLs and source binding;
- `aismixer` and `nmea_sproxy` lifecycle scripts, and the OpenWrt package
  recipe and init scripts; and
- proxy serial input, UDP/UDPSEC output, configuration deprecation notices,
  station identity handling, and service layout.

## UDPSEC mobile recovery validation

The UDPSECv2 continuity work released in v0.3.0 has its own acceptance suite
next to the regular tests. A fault-injection lab replays field-derived
scenarios — lost pings and pongs, short blackholes, transient local network
errors, address changes, and long outages — against the station forwarding
loop and the mixer listener code, with simulated time and a simulated network.
The work was reviewed independently before it was closed.

| Area | Status |
| --- | --- |
| Class A, same-tuple liveness recovery | Project-test validated and **field observed** on a real road run with an earlier development build, before the v0.3.0 tag |
| Class B, live address-change migration | Project-test validated, including end-to-end tests over a simulated network; **not yet field proven** |
| Class C, fresh establishment after terminal loss | Project-test validated and field observed with an earlier development build |

Explicitly not verified, and not claimed:

- behaviour on real sockets under real network load, and real CGNAT mapping
  lifetimes;
- liveness recovery and path migration on OpenWrt: the `0.3.0-r1` packages
  include them, but no verification there is documented;
- the interaction of the input pause after a local send error with the real
  256-line serial queue; with the default 5-second retry interval, a feed above
  about 50 lines per second can overflow it during one pause;
- a real `SIGTERM` delivered through the full `main()` path; and
- a run on a physical Python 3.11 interpreter, as on Debian 12 and Raspberry
  Pi OS 12; pre-3.12 `asyncio` cancellation behaviour was only emulated in
  tests.

Specialists can find the scenario matrix, evidence classes, and dated
provenance in the
[recovery baseline](https://github.com/iliyan85/aismixer/blob/main/tests/udpsec_recovery/UDPSEC_V2_RECOVERY_BASELINE.md).
Release-line interoperability is covered on
[Release and Compatibility](Release-and-Compatibility).

## Historical authenticated ECDHE validation baseline

This dated record belongs to the v0.2.0-era handshake introduction. The
completed 2026-07-28 validation associated with main merge
[`0c8c01b1`](https://github.com/iliyan85/aismixer/commit/0c8c01b1bbbcc5783364744753fc3aca044a85c5)
recorded:

- full suite: `1797 passed, 18 skipped`;
- focused confirmation regression: `40 passed, 249 deselected`.

The broader engineering validation covered:

- real IPv4 UDP loopback and native IPv6 `::1`;
- same-address rekey with fresh directional keys and rejection of the old C2S
  and S2C keys after promotion;
- loss of ServerHello, the confirmation ping, and the final confirmation pong,
  including fresh-handshake recovery;
- peer-address and source-port isolation plus pending/active state selection;
- the installed `/opt/nmea_sproxy` module layout imported under a
  `python -I -B` test harness;
- malformed and adversarial ClientHello and DATA corpora, with listener
  exception containment and recovery to later valid traffic;
- controlled forward-secrecy evidence and static audit that runtime ECDH uses
  ephemeral rather than long-term identity keys; and
- inspection that pending and active state retain directional cipher contexts
  and private nonce state, not ephemeral private keys or raw shared secrets.

These results are dated engineering evidence for the merged implementation,
not a permanent suite-size promise or formal cryptographic verification.

## Processor and egress coverage

Current high-level coverage includes:

- the synchronous `DataPlaneProcessor` protocol and immutable
  `ProcessingSnapshot`, `ProcessorOutput`, and `OutputBatch` values;
- `PythonDataPlaneProcessor` parity with established parsing, assembly, TAG,
  routing, and deduplication semantics;
- immutable dense numeric target identity, compilation before routing-snapshot
  installation, and absence of target-name lookup from the production hot
  path;
- one UTF-8 encoding per emitted sentence, exact CRLF-terminated bytes,
  separate multipart fragment payloads, and bytes-preserving forwarding;
- stage orchestration, one processor call per admitted work item, complete
  ordered output batches, and sequential egress;
- the completion barrier, including empty local completion, non-empty batch
  ordering, and prevention of later-frame processor runahead;
- processor and egress failure behavior without rollback, retry, or replay;
- fail-fast supervision across essential tasks, including real failure,
  unexpected normal return, internal cancellation, external cancellation, and
  partial task-creation failure;
- fan-in reader ownership and cleanup, including empty fan-in behavior; and
- UDPSEC owned-socket cleanup after bind failure, runtime failure, and
  cancellation.

## Deterministic state testing

Deduplication, assembly, and secure state accept or use controllable monotonic observations in focused tests. This lets tests verify:

- the exact `age >= ttl` boundary;
- duplicate non-refresh;
- expiry before capacity eviction;
- deterministic live-victim selection;
- state replacement and reset behavior; and
- mutually exclusive removal accounting.

Their frozen statistics snapshots can be compared without advancing clocks or
performing cleanup. Earlier snapshots remain unchanged. These detailed
component-state surfaces support regression and future differential
conformance; the runtime statistics methods expose separate stage, processor,
egress, and traffic metrics rather than these internal lifecycle objects.

Campaign C changed the production representation path without replacing the
established lifecycle model: the scanner is bytes-native, while the Python
assembler materializes and stores sentence strings. Campaign E made the
processor-output boundary bytes-native without claiming a bytes-native
assembler or end-to-end zero-copy processing.

## Processor comparison and future differential execution

Any future processing implementation should be compared with Python for
observable outputs rather than private object layout. The synchronous
`DataPlaneProcessor` protocol and its immutable input, snapshot, and output
values now provide the current Python-side comparison boundary. Tested
observables include:

- ordered exact NMEA/TAG byte payloads;
- emitted TAG metadata;
- selected process-local numeric egress targets, with external target-name
  compilation tested separately;
- deduplication decisions;
- assembly and lifecycle outcomes;
- deterministic discarded keys;
- explicit no-output cases; and
- contract-relevant statistics.

`PythonDataPlaneProcessor` is the sole production processor and remains the
behavioural reference. There is no second or native implementation, so
differential native execution does not run today. A native API or ABI,
bindings, benchmarks, and multiprocessing architecture remain deferred work
rather than compatibility or performance claims.

See [Native-Ready Reference Foundation](Native-Ready-Reference-Foundation).

## Platform behavior

Core service and pure tests are developed on Windows and POSIX environments.

The routing control listener requires POSIX Unix-domain socket support. Listener integration tests skip on unsupported Windows asyncio environments; those skips are not failures. Production control-socket verification should occur on Linux, WSL, Raspberry Pi OS, or another supported POSIX environment.

`nmea_sproxy` serial input accepts Linux device paths and Windows COM names in manual mode. Repository systemd installation is Linux-oriented and does not provide Windows Service integration.

## Documentation validation

Wiki-only changes should check:

- Markdown headings, fences, and tables;
- internal Wiki-link resolution and case;
- sidebar reachability and intentional legacy aliases;
- external repository links and their `main` branch;
- local-path leakage;
- `git diff --check`; and
- a final repository status review.

The [behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md) remains the normative source for exact processing compatibility.
