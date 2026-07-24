# Testing and Compatibility

The main repository test command is:

```bash
python -m pytest
```

Do not hardcode a suite count in current documentation or release notes; the suite changes over time. Historical closure counts belong only to a dated audit baseline.

## Tested areas

The current suite covers:

- ingress-event acceptance and recovery after rejected input;
- supported VDM/VDO extraction;
- multipart ordering, duplicates, conflicts, expiry, limits, capacity, reset, and statistics;
- forwarding-owned TAG `s`, `c`, and `g` behavior;
- global and target-scoped deduplication, limits, reset, and statistics;
- UDPSEC cryptographic compatibility and secure replay/session/nonce lifecycle;
- source and target identities;
- logical routing, immutable snapshots, and generations;
- routing-control service, protocol, Unix transport, client, and `aismixerctl`;
- endpoint ACLs and source binding;
- AISMixer and `nmea_sproxy` lifecycle scripts; and
- proxy serial input, UDP/UDPSEC output, liveness, and service layout.

## Deterministic state testing

Deduplication, assembly, and secure state accept or use controllable monotonic observations in focused tests. This lets tests verify:

- the exact `age >= ttl` boundary;
- duplicate non-refresh;
- expiry before capacity eviction;
- deterministic live-victim selection;
- state replacement and reset behavior; and
- mutually exclusive removal accounting.

Their frozen statistics snapshots can be compared without advancing clocks or performing cleanup. Earlier snapshots remain unchanged. These inspection surfaces support regression and future differential conformance, but no runtime metrics exporter currently exposes them.

## Differential-conformance surface

Any future processing implementation should be compared with Python for observable outputs rather than private object layout:

- ordered NMEA sentences;
- emitted TAG metadata;
- selected routing targets;
- deduplication decisions;
- assembly and lifecycle outcomes;
- deterministic discarded keys;
- explicit no-output cases; and
- contract-relevant statistics.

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
