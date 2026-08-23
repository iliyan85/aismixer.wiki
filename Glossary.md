# Glossary

| Term | Definition |
|---|---|
| AISMixer | Overall project and ecosystem for AIS stream processing, including `aismixer`, `nmea_sproxy`, `aismixerctl`, packaging, protocols, configuration, and supporting tooling. |
| `aismixer` | Long-running mixer/router service and executable; also the OpenWrt package in package contexts. |
| AIS | Automatic Identification System, the maritime radio data system used by vessels and stations. |
| NMEA 0183 | Text sentence format commonly used to carry AIS data between receivers and software. |
| AIVDM | NMEA AIS sentence carrying received vessel or station AIS data. |
| AIVDO | NMEA AIS own-vessel sentence. `aismixer` accepts it directly, as does `nmea_sproxy`. |
| ingress | Input side of the `aismixer` service; currently direct UDP and UDPSEC listeners. |
| egress | Output side of the `aismixer` service; currently UDP forwarders. |
| UDPSEC | AISMixer's authenticated encrypted UDP transport used between `nmea_sproxy` and `aismixer`. |
| ECDHE | Ephemeral Elliptic Curve Diffie-Hellman key agreement. UDPSEC creates fresh P-256 ephemeral keypairs for each handshake; long-term identity keys authenticate the transcript but do not derive the shared secret. |
| C2S | Client-to-server direction. In UDPSEC, `nmea_sproxy` owns the directional AES-256-GCM key for encryption and `aismixer` owns it for decryption. |
| S2C | Server-to-client direction. In UDPSEC, `aismixer` owns the directional AES-256-GCM key for encryption and `nmea_sproxy` owns it for decryption. |
| `nmea_sproxy` | Station-side proxy that forwards one local UDP or serial input to one UDPSEC or explicit plain UDP output. |
| `IngressFrame` | Immutable accepted-ingress representation containing a bytes payload, ingress and source identity, assembler key, TAG alias candidate, applicable peer data, and explicit payload text mode. Built-in UDP and UDPSEC producers enqueue frames directly. |
| `IngressEvent` | Legacy compatibility input. A valid event with a string payload is adapted once to an `IngressFrame`; invalid compatibility events are ignored before routing. |
| `PayloadTextMode` | Explicit frame text provenance used when text must be materialized: `UTF8_IGNORE` for direct bytes semantics or `UTF8_SURROGATEPASS` for compatible legacy and secure text. |
| `ParsedSentence` | Parse-once scanner/parser result that retains its `IngressFrame`, immutable byte spans, fragment fields, and relevant TAG metadata until text slices are required. |
| half-open span | Immutable byte range `[start, end)` whose start is included and end is excluded. Scanner spans point into the original frame payload. |
| `feed_parsed_outcome()` | Production assembler entry point for `ParsedSentence` fragment data. It shares the established lifecycle implementation with legacy string APIs. |
| `feed_outcome()` | Supported legacy string assembler API. It remains a compatibility surface, not the production scanner/parser entry point. |
| `source_id` | Internal opaque routing identity for an ingress source, such as `udp:roof_receiver` or `udpsec:rPiAIS002`. |
| target name | Operator-facing opaque string for a named egress destination, such as `udp:aishub`. Configuration, control/status surfaces, and `RouteDefinition.to` remain string-facing. |
| `EgressTargetId` | Dense zero-based integer assigned by one `Forwarder` to a configured destination. Numeric IDs include unnamed legacy destinations, are process-local, and are neither configuration values nor stable external identifiers. |
| logical zone | Named set expression that resolves to source IDs for routing. It is not a map area or AIS payload filter. |
| route | Ordered declaration from one logical zone to one or more external target names. |
| `RoutingTable` | Immutable routing table containing resolved zones and string-facing route declarations. An installed table also carries the complete compiled numeric target-only plan used by production matching. |
| routing snapshot | One `RoutingState` view containing a generation number and either an active `RoutingTable` or disabled routing. |
| `ProcessingSnapshot` | Immutable target-only processor view bound after processing capacity becomes available: routing generation, deduplication mode, and ordered numeric egress target IDs. It contains no routing table, compiled program, transport, queue, future, or asyncio object. |
| `ProcessingWorkItem` | Immutable admission-time pair of the exact `IngressFrame` and its bound `ProcessingSnapshot`. A waiting frame has no work item; an admitted work item keeps its routing view. |
| `DataPlaneProcessor` | Synchronous protocol that processes one accepted `IngressFrame` with one `ProcessingSnapshot` and returns one ordered `OutputBatch`. |
| `ProcessorOutput` | One fully formatted emitted sentence as exact immutable bytes plus its explicit ordered numeric target IDs. An empty target tuple is valid. |
| `OutputBatch` | Immutable ordered processor result containing `ProcessorOutput` values. An empty batch is valid and carries no completion future, transport, queue, or other runtime state. |
| generation | Process-local integer incremented each time routing is replaced or disabled. |
| legacy broadcast mode | Mode used when no routing table is active; accepted output is deduplicated globally and dispatched to every configured UDP destination through its numeric registry ID. |
| routing mode | Mode used when a routing table is active; `source_id` selects numeric egress IDs from the plan compiled from operator-facing target names. |
| data plane | Runtime path that accepts direct or adapted ingress frames, binds one numeric target-only processing view at bounded admission, scans bytes into parse-once sentence metadata, assembles NMEA strings, deduplicates output, constructs exact output bytes, and dispatches them through numeric egress. |
| control plane | Optional local Unix-domain path for routing status/replacement/disable and read-only process-local runtime statistics. |
| target-scoped deduplication | Routing-mode deduplication where each process-local numeric `EgressTargetId` has its own duplicate scope; external target names are compiled before processing. |
| `aismixerctl` | Installed and repository-available one-shot CLI and interactive shell for the optional Unix-domain control socket. |
| `AssemblyKey` | Multipart identity tuple: assembler identity, sequential ID, channel, and declared total. The fragment ordinal and TAG `g` are not fields. |
| assembler identity | Runtime multipart source identity. Current UDP and UDPSEC adapters use the observed peer IP and port; this is separate from routing `source_id`. |
| authoritative owner | The single component whose state determines whether an item exists and how its lifecycle changes. Auxiliary indexes are not second state models. |
| lifecycle outcome | A classified state transition or processing result, such as completion, conflict, expiry, capacity eviction, replacement, or reset. |
| monotonic time | Local duration clock used for deduplication, assembly, replay, session, and nonce lifecycle. It is unaffected by wall-clock adjustments. |
| wall time | Calendar/protocol time used where an externally meaningful timestamp is required, such as UDPSEC handshake freshness or pong output. |
| immutable statistics snapshot | Frozen point-in-time counters and sizes whose read performs no cleanup or clock observation. |
| runtime statistics | Fresh immutable queue, processor, egress-operation, input-traffic, output-traffic, or aggregate observations. They are process-local, in-memory, pull-based, and non-durable. |
| Worker Readiness | Campaign F's bounded, explicitly owned, observable in-process boundaries. It prepares for later process separation but does not mean worker processes exist. |
| process-local | Owned by one running process; not automatically shared, persisted, or restored after restart. |
| UDPSEC replay record | Bounded process-local record keyed exactly by `build_handshake_replay_key(client_auth_digest, client_signature)` after ClientHello authentication. The peer address is not part of this identity. |
| secure session | Address-bound UDPSEC state containing authenticated station identity, separate C2S and S2C AES-GCM owners, and a private nonce set. It is either pending or active. |
| pending session | Candidate UDPSEC state installed when the server accepts ClientHello and produces ServerHello. It has a fixed creation-based lifetime and does not replace a same-address active session; strict sequence-zero confirmation is required for promotion. |
| active session | Confirmed UDPSEC state created by promotion. It replaces the same-address active entry as one transition and is refreshed only by fully validated encrypted active traffic. |
| sequence-zero confirmation | Encrypted C2S ping with exact integer sequence `0` that admits its nonce and promotes pending state; the server answers with an encrypted S2C sequence-zero pong. |
| data nonce | Exact 12-byte AES-GCM nonce whose replay identity is scoped to one pending or active session. Each owner has a bounded private nonce set, and promotion transfers the pending set into active state. |

Emitted TAG `s` and internal `source_id` are separate concepts. TAG `s` is output metadata. `source_id` is internal routing identity.

See [State, Lifecycle, and Limits](State-Lifecycle-and-Limits) for the comparative state model.
