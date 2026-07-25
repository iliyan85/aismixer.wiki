# Processing and Routing Model

This page follows one accepted `IngressFrame` through the current Python data
plane. The [Architecture Overview](Architecture) describes component
ownership, the
[Data Representation and Processing Boundary](Data-Representation-and-Processing-Boundary)
explains Campaign C in detail, and the
[behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md)
is normative for exact observable edge cases.

## Frame sequence

```text
queue retrieval
    |
direct IngressFrame or one legacy IngressEvent adapter
    |
capture routing snapshot
    |
match frame.source_id once when a table is active
    |
scan frame bytes into immutable half-open spans
    |
parse fragment and associated TAG metadata once
    |
feed_parsed_outcome()
    |
resolve forwarding-owned multipart metadata
    |
deduplicate one logical message
    |
write outbound TAG metadata
    |
send to UDP destination(s)
```

## Frame boundary

Built-in UDP and UDPSEC producers enqueue immutable `IngressFrame` objects, and
`mixer_loop()` transports queue items unchanged. The forwarding core accepts a
direct frame by object identity.

Legacy `IngressEvent` remains supported through one adapter when `raw_line` is
a `str`, including a subclass. A non-string compatibility payload and any
unsupported queue item are ignored before routing or scanning; later items
continue normally. After adaptation there is only one processing pipeline.

An accepted frame can contain zero, one, or several supported AIS sentences.
With routing enabled, even an empty frame or one containing no accepted
sentence acquires its frame-level snapshot and match, then produces no output.

## One routing decision per frame

When `RoutingState` is supplied, the consumer captures one immutable snapshot
for the accepted frame:

1. If the snapshot contains a table, it matches `frame.source_id` once.
2. All extracted sentences reuse the same matched target tuple.
3. A concurrent `routing.replace` or `routing.disable` affects a later accepted
   frame.

An invalid compatibility event or unsupported queue item acquires no snapshot.
A missing routing state or snapshot with `table=None` uses legacy behavior and
performs no route match.

Routing identity is not emitted TAG metadata:

```text
source_id     -> internal routing match
target_id     -> named UDP egress selection
TAG s         -> output label
assembler key -> multipart correlation
```

See [Routing Engine](Routing-Engine) for logical zones, route order, and canonical IDs.

## Scanning, parsing, and multipart timing

The bytes-native scanner recognizes supported VDM and VDO talker/family
combinations, requires `*` plus two hexadecimal checksum characters, and
preserves match order. It returns immutable half-open sentence and associated
TAG spans into the original frame payload. Scanning itself does not decode or
copy their text, and it does not recompute the NMEA checksum.

`ParsedSentence` retains those spans and the frame while fragment fields and
relevant TAG metadata are parsed once. Production passes it to
`feed_parsed_outcome()`. The legacy string APIs `feed()` and `feed_outcome()`
remain available and converge on the same assembler lifecycle.

A single sentence proceeds immediately. A multipart fragment may only update a
pending group and produce no output. When a later frame completes that group,
the completing frame's routing snapshot and target match govern the completed
output.

The Python assembler materializes and stores exact sentence strings and
returns them in NMEA ordinal order. It is not bytes-native. AISMixer does not
decode and merge their AIS payload into a replacement sentence.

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
| Match | None | One `frame.source_id` match per frame |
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
