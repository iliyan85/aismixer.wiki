# Processing and Routing Model

This page follows one accepted `IngressFrame` through the current Python data
plane. The [Architecture Overview](Architecture) describes component
ownership, the
[Data Representation, Processor, and Runtime Boundary](Data-Representation-and-Processing-Boundary)
explains the cumulative Campaign C through Campaign E boundaries, and the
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
construct the complete ordered OutputBatch
with exact bytes and numeric target IDs
        /                         \
empty batch                   non-empty batch
completes locally                |
                       private completion barrier
                                |
              sequential numeric egress through
                    Forwarder.send_to_ids()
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
processor call, then returns an empty `OutputBatch` that completes locally.

## One routing decision per frame

When `RoutingState` is supplied, the processor stage captures one immutable
routing-state snapshot for the accepted frame. It resolves the complete
processor view before invoking the processor:

1. If the routing-state snapshot contains a table, orchestration calls
   `match_target_ids(frame.source_id)` once.
2. It constructs `ProcessingSnapshot` from the generation,
   `DeduplicationMode.PER_TARGET`, and the ordered numeric target tuple.
3. All extracted sentences reuse that target-only processor view.
4. A concurrent `routing.replace` or `routing.disable` affects a later accepted
   frame.

An invalid compatibility event or unsupported queue item acquires no snapshot.
A missing routing state produces generation `0`. That and a routing-state
snapshot with `table=None` produce a `GLOBAL` `ProcessingSnapshot` containing
all numeric forwarder IDs and perform no route match.

`ProcessingSnapshot` is not the routing-state snapshot or compiled routing
program. It contains only `routing_generation`, `deduplication_mode`, and
resolved numeric `target_ids`; it contains no `RoutingTable`, target-name
mapping, queue, transport, `Future`, or asyncio object.

Routing identity is not emitted TAG metadata:

```text
source_id            -> internal routing match
external target name -> configuration, control, status, and CLI
numeric target ID    -> process-local egress and deduplication identity
TAG s                -> output label
assembler key        -> multipart correlation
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
| Active routing-state table | None | Immutable table with a compiled numeric target-only plan |
| Processor mode | `GLOBAL` | `PER_TARGET` |
| Target resolution | All dense numeric forwarder IDs | One `match_target_ids(frame.source_id)` call per frame |
| Dedup scope | One global scope | One independent scope per numeric target ID |
| Egress IDs | All configured UDP destinations | Numeric IDs compiled from matched external target names |
| Unnamed forwarder | Has a numeric ID and participates | Has no external name and cannot be a route target |

Multiple matching routes may name the same target. The compiled numeric result
retains the first occurrence only, so that target is selected at most once by
the routing decision. Numeric IDs are dense zero-based positions in the
current forwarder registry. They are process-local implementation values, not
configuration values or stable external identifiers.

Two ingress sources routed to the same target share that target's deduplication scope. Source identity does not add a second scope dimension.

## Processor batch and egress boundary

For a completed multipart group, AISMixer decides the output group ID once and
constructs fragment outputs in ordinal order. The first output fragment
receives primary TAG `c`, `s`, and `g`; continuation fragments receive the
continuation TAG form containing `g`.

`DataPlaneProcessor.process(frame, snapshot)` is synchronous. The sole
production implementation, `PythonDataPlaneProcessor`, completes scanning,
parsing, assembly, multipart TAG-context observation and cleanup,
deduplication, outbound TAG formatting, and construction of the entire ordered
`OutputBatch` before the first asynchronous send begins. Those processor
effects are complete even if later dispatch fails.

`OutputBatch` is the public ordered result and contains only
`ProcessorOutput` values. Each `ProcessorOutput` is one fully formatted emitted
sentence with an exact immutable `bytes` message and explicit ordered numeric
`target_ids`; an empty target tuple is valid. Neither contract contains a
completion `Future`, transport, queue, or runtime state.

`core.output_builder.build_output_bytes()` is the sole production output
builder. It delegates TAG formatting to the canonical meta writer, appends
exactly one CRLF to the complete emitted sentence, and performs one UTF-8
encoding. Each multipart fragment is built as its own payload; the group is
never concatenated into one network payload.

An empty `OutputBatch` requires no egress handoff and completes locally. For a
non-empty batch, the processor stage places one private envelope on the egress
queue and awaits its completion `Future`. Removing the envelope from the queue
is not completion: the processor stage does not consume the next ingress item
until egress has successfully dispatched the batch's final output.

The egress stage visits outputs sequentially in stored order and calls only
`Forwarder.send_to_ids(output.target_ids, output.message)`. The forwarder then
visits selected destinations sequentially. It receives bytes, performs no
encoding or normalization, and reuses the same bytes object for every selected
destination. Debug decoding changes only the display view.
`Forwarder.send()` and string-targeted `send_to()` remain compatibility APIs,
not production orchestration paths.

A dispatch failure prevents every later output in that batch from being
attempted. It does not roll back processor state, deduplication admission,
multipart metadata cleanup, already dispatched output, or later outputs that
were already constructed synchronously.

If the processor fails, no batch is handed to egress. If egress fails, the
failure crosses the completion barrier. Either failure propagates through
process-local supervision, and no later frame is processed. There is no retry,
rollback, replay, transaction, network-delivery acknowledgement, or
partial-dispatch recovery guarantee.

The completion future and batch envelope are private runtime mechanisms. They
are not part of `DataPlaneProcessor`, `ProcessingSnapshot`, or
`ProcessorOutput`, and they are not an ingress or network-delivery
acknowledgement.

## Empty-target semantics

An empty target tuple has different meaning in the two processor modes:

- `GLOBAL + ()` means there are no configured destinations. Global processing
  and deduplication still occur. A unique logical message is formatted and may
  produce a `ProcessorOutput` with `target_ids=()`; egress dispatches no
  datagram, but that non-empty batch still crosses the private completion
  barrier.
- `PER_TARGET + ()` means routing is active but no target matched. There is no
  global deduplication admission, the output builder is not invoked, no
  `ProcessorOutput` is emitted, and the processor returns an empty
  `OutputBatch`. Parsing, assembly, and multipart metadata cleanup still
  occur.

This is an architectural distinction. For exact edge cases, see the
[behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md).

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
