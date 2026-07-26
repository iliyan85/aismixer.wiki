# Processing and Routing Model

This page follows one accepted `IngressFrame` through the current Python data
plane. The [Architecture Overview](Architecture) describes component
ownership, the
[Data Representation, Processor, and Runtime Boundary](Data-Representation-and-Processing-Boundary)
explains the cumulative Campaign C and Campaign D boundaries, and the
[behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md)
is normative for exact observable edge cases.

## Frame sequence

```text
ingress fan-in into the shared processor queue
    |
compatibility coercion: direct IngressFrame or one legacy IngressEvent adapter
    |
acquire exactly one immutable ProcessingSnapshot
    |
call DataPlaneProcessor.process(frame, snapshot) exactly once
    |
PythonDataPlaneProcessor scans, parses, assembles, and deduplicates
    |
construct the complete ordered tuple[ProcessorOutput, ...]
        /                         \
empty tuple                   non-empty tuple
completes locally                |
                       private completion barrier
                                |
                    egress sends sequentially
                         in tuple order
```

## Frame boundary

Built-in UDP and UDPSEC producers enqueue immutable `IngressFrame` objects, and
ingress fan-in transports queue items unchanged from the producers' input
queues into one shared processor queue. Fan-in performs no compatibility
coercion, routing, scanning, parsing, assembly, deduplication, or sending.
The processor stage accepts a direct frame by object identity.

Legacy `IngressEvent` remains supported through one adapter when `raw_line` is
a `str`, including a subclass. A non-string compatibility payload and any
unsupported queue item are ignored before routing-snapshot acquisition or
processor invocation; later items continue normally. After adaptation there is
only one processing pipeline.

An accepted frame can contain zero, one, or several supported AIS sentences.
With routing enabled, even an empty frame or one containing no accepted
sentence acquires its frame-level snapshot and match and receives one
processor call, then returns an empty output tuple that completes locally.

## One routing decision per frame

When `RoutingState` is supplied, the processor stage captures one immutable
snapshot for the accepted frame, adapts it to `ProcessingSnapshot`, and passes
it to the processor:

1. If the snapshot contains a table, `PythonDataPlaneProcessor` matches
   `frame.source_id` once.
2. All extracted sentences reuse the same matched target tuple.
3. A concurrent `routing.replace` or `routing.disable` affects a later accepted
   frame.

An invalid compatibility event or unsupported queue item acquires no snapshot.
A missing routing state produces generation `0` with no table. That and a
captured snapshot with `table=None` use legacy behavior and perform no route
match.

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

## Processor batch and egress boundary

For a completed multipart group, AISMixer decides the output group ID once and
constructs fragment outputs in ordinal order. The first output fragment
receives primary TAG `c`, `s`, and `g`; continuation fragments receive the
continuation TAG form containing `g`.

`DataPlaneProcessor.process(frame, snapshot)` is synchronous. The sole
production implementation, `PythonDataPlaneProcessor`, completes routing
matching, scanning, parsing, assembly, multipart TAG-context observation and
cleanup, deduplication, outbound TAG formatting, and construction of the
entire ordered `ProcessorOutput` tuple before the first asynchronous send
begins. Those processor effects are complete even if later dispatch fails.

An empty tuple requires no egress handoff and completes locally. For a
non-empty tuple, the processor stage places one private batch on the egress
queue and awaits its completion future. Removing the batch from the queue is
not completion: the processor stage does not consume the next ingress item
until egress has successfully dispatched the batch's final output.

The egress stage sends outputs sequentially in tuple order. Broadcast
dispositions use the existing `Forwarder.send()` path; targeted dispositions
use `Forwarder.send_to()` with the named target IDs. A send failure prevents
every later output in that batch from being sent. It does not roll back
processor state, deduplication admission, multipart metadata cleanup, already
sent output, or later outputs that were already constructed synchronously.

If the processor fails, no batch is handed to egress. If egress fails, the
failure crosses the completion barrier. Either failure propagates through
process-local supervision, and no later frame is processed. There is no retry,
rollback, replay, transactional delivery, durable acknowledgement, or
partial-send recovery guarantee.

The completion future and batch envelope are private runtime mechanisms. They
are not part of `DataPlaneProcessor`, `ProcessingSnapshot`, or
`ProcessorOutput`, and they are not an ingress or network-delivery
acknowledgement.

## Process-local runtime supervision

Plain UDP producers, UDPSEC producers, ingress fan-in, the processor stage, and
the egress stage are essential tasks supervised together within the one Python
process. Fan-in privately owns and supervises its per-input reader tasks.
Failure or unexpected normal return ends the runtime after siblings are
cancelled and awaited; unexpected internal cancellation is reported as a
role-named runtime failure, while external cancellation remains
`CancelledError`.

This is single-process asyncio task supervision. It supplies fail-fast
termination and cleanup, not cross-process supervision, worker restart,
automatic service restart, retry, replay, or durable recovery.

## Related pages

- [Multipart NMEA Assembly](Multipart-NMEA-Assembly)
- [TAG Handling](TAG-Handling)
- [Deduplication](Deduplication)
- [Routing Engine](Routing-Engine)
- [Runtime Routing Control](Runtime-Routing-Control)
- [State, Lifecycle, and Limits](State-Lifecycle-and-Limits)
