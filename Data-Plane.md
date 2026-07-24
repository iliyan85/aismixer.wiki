# Processing and Routing Model

This page follows one accepted `IngressEvent` through the current Python data plane. The [Architecture Overview](Architecture) describes component ownership; the [behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md) is normative for exact observable edge cases.

## Event sequence

```text
queue retrieval
    |
isinstance(raw_line, str)
    |
capture routing snapshot
    |
match source_id once when a table is active
    |
extract supported AIS NMEA sentences in input order
    |
parse immediately preceding TAG metadata
    |
single fast path or multipart assembly
    |
resolve forwarding-owned multipart metadata
    |
deduplicate one logical message
    |
write outbound TAG metadata
    |
send to UDP destination(s)
```

## Event boundary

The forwarding core accepts `str` instances, including subclasses. It ignores any other `raw_line` value before routing or extraction and continues consuming later events.

An accepted string can contain zero, one, or several supported AIS sentences. With routing enabled, even a string containing no accepted sentence acquires its event-level snapshot and match, then produces no output.

## One routing decision per event

When `RoutingState` is supplied, the consumer captures one immutable snapshot for the accepted string event:

1. If the snapshot contains a table, it matches the event's routing `source_id` once.
2. All extracted sentences reuse the same matched target tuple.
3. A concurrent `routing.replace` or `routing.disable` affects the next accepted string event.

A non-string event acquires no snapshot. A missing routing state or snapshot with `table=None` uses legacy behavior.

Routing identity is not emitted TAG metadata:

```text
source_id     -> internal routing match
target_id     -> named UDP egress selection
TAG s         -> output label
assembler key -> multipart correlation
```

See [Routing Engine](Routing-Engine) for logical zones, route order, and canonical IDs.

## Extraction and multipart timing

The extractor recognizes supported VDM and VDO talker/family combinations, requires `*` plus two hexadecimal checksum characters, and preserves match order. It does not recompute the NMEA checksum.

A single sentence proceeds immediately. A multipart fragment may only update a pending group and produce no output. When a later event completes that group, the completing event's routing snapshot and target match govern the completed output.

The assembler returns original sentence strings in NMEA ordinal order. AISMixer does not decode and merge their AIS payload into a replacement sentence.

## Logical deduplication

Deduplication occurs after assembly and before outbound TAG construction:

| Message | Logical identity |
|---|---|
| Single sentence | Exact extracted sentence string |
| Multipart group | Ordered tuple of exact extracted sentence strings |

The multipart decision is group-atomic. A rejected tuple produces no fragments; an accepted tuple makes the whole ordered group eligible for emission.

Ingress TAG metadata is not part of either deduplication key.

## Legacy and routing modes

| Behavior | Legacy mode | Routing mode |
|---|---|---|
| Active table | None | Immutable compiled `RoutingTable` |
| Match | None | One `source_id` match per event |
| Dedup scope | One global scope | One independent scope per `target_id` |
| Egress | All configured UDP forwarders | Matched named UDP targets |
| Unnamed forwarder | Allowed | Cannot be a route target |

Multiple matching routes may name the same target. Target IDs are deduplicated at first occurrence, so that target receives at most one copy from the routing decision.

Two ingress sources routed to the same target share that target's deduplication scope. Source identity does not add a second scope dimension.

## Output and failure boundary

For a completed multipart group, AISMixer decides the output group ID once and emits fragments in ordinal order. The first output fragment receives primary TAG `c`, `s`, and `g`; continuation fragments receive the continuation TAG form containing `g`.

UDP destinations and multipart fragments are sent sequentially. Dedup admission and metadata consumption occur before delivery is known to have succeeded. There is no transactional rollback, replay, or partial-send recovery guarantee.

## Related pages

- [Multipart NMEA Assembly](Multipart-NMEA-Assembly)
- [TAG Handling](TAG-Handling)
- [Deduplication](Deduplication)
- [Routing Engine](Routing-Engine)
- [Runtime Routing Control](Runtime-Routing-Control)
- [State, Lifecycle, and Limits](State-Lifecycle-and-Limits)
