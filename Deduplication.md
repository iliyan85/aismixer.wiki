# Deduplication

Deduplication is near-real-time suppression of exact logical NMEA messages. It
is process-local and in memory; it is not persistent storage or long-term
replay history.

The `aismixer` service applies the decision after any required multipart
assembly and before outbound TAG rendering and UDP dispatch. Both `!AIVDM` and
`!AIVDO` use this same path. The canonical
[behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md)
is normative for exact observable edge cases.

## Authoritative State

One process-local `Deduplicator` owns all retained entries. Its mapping is the
authoritative state; an ordered expiry index supports incremental cleanup and
deterministic eviction.

The Python constructor defaults are:

| Setting | Default | Current service wiring |
|---|---:|---|
| `ttl` | 30 seconds | 30 seconds |
| `max_entries` | `None` | `None` |
| clock | `time.monotonic` | default monotonic clock |

`max_entries` may be `None` or a positive integer when constructing the Python
object. It is not an `aismixer` YAML configuration option. Because the running
service uses `None`, its deduplication cache currently has no capacity bound.

## Logical Keys

A single-sentence message uses its exact extracted NMEA sentence string as the
logical key.

A completed multipart message uses one ordinal-ordered tuple of its exact
extracted NMEA sentence strings. The decision is made once for the tuple before
any fragment is emitted:

- an exact repeated tuple is suppressed in full;
- a tuple that differs in any fragment is a different logical message and may
  be emitted in full.

Ingress TAG metadata is not part of either key. The scanner and parser retain
the associated TAG in a span and metadata object separate from the matched
sentence span, and deduplication does not decode AIS payload semantics.

## Scopes

### Legacy Broadcast Mode

When the active routing table is `None`, one global scope is used. An accepted
logical message is recorded once and then broadcast to every configured
forwarder. Internally, the frame's target-only `ProcessingSnapshot` carries
the `Forwarder` registry's ordered numeric IDs for all configured
destinations, including unnamed forwarders.

An empty forwarder registry does not skip global deduplication or output
construction. An accepted message may produce a `ProcessorOutput` with an
explicit empty target tuple; egress then dispatches no datagram.

### Routing Mode

Operators and control clients continue to name targets with strings such as
`udp:aishub` and `udp:local_debug`. Before a routing table is installed, those
names are compiled to immutable, dense, process-local numeric egress target
IDs. Each matched numeric ID is a separate deduplication scope.

Overlapping routes to the same target do not produce another target occurrence.
Ingress `source_id` is not an additional deduplication dimension: two ingress
sources routed to the same external target name share its compiled numeric
scope.

After shared processing capacity becomes available, fan-in captures one
routing snapshot for the `IngressFrame`, calls
`match_target_ids(frame.source_id)` once when its table is active, and binds
the resulting ordered numeric tuple in a `ProcessingSnapshot`. It then binds
the frame and snapshot into one `ProcessingWorkItem`. All accepted sentences
from the frame share that tuple;
`PythonDataPlaneProcessor` and `Deduplicator` perform no target-name lookup. A
waiting frame has no snapshot; an admitted work item keeps its tuple.

When per-target routing matches no target, no global deduplication admission
occurs, the output builder is not invoked, and the processor returns an empty
`OutputBatch`.

Scope independence is identity independence, not a separate capacity quota.
If `max_entries` is configured in Python, the one cap is shared by:

- the legacy global scope;
- every explicit target scope;
- single-sentence string keys;
- multipart tuple keys.

## TTL and Admission

Each retained entry records its original acceptance time using the local
monotonic clock:

```text
live     while age < ttl
expired  when age >= ttl
```

Rejecting a live duplicate does not refresh that insertion time. A message can
therefore become eligible again at the exact TTL boundary even if duplicate
observations occurred in between.

Before admitting a unique key, the deduplicator removes the expired ordered
prefix. When a positive `max_entries` is configured and the cache remains full,
it evicts the oldest currently live insertion. A rejected live duplicate does
not cause capacity eviction.

Cleanup is driven by deduplication operations or an explicit
`cleanup_expired()` call; there is no background cleanup task. Physical cleanup
may therefore wait for later activity, but an entry at the exact TTL boundary
is not treated as live.

## Reset and Statistics

`reset()` clears retained entries and the expiry ordering. Every call,
including an empty reset, increments the reset-call counter. It preserves the
configured TTL, clock, capacity, other cumulative decision/removal counters,
and historical peak.

`stats()` returns an immutable `DedupStats` snapshot:

| Field | Meaning |
|---|---|
| `accepted` | Unique admissions |
| `duplicates` | Rejected live duplicates |
| `expired` | Entries removed by TTL expiry |
| `capacity_evicted` | Live entries removed for bounded admission |
| `resets` | Reset calls |
| `current_entries` | Entries retained at the instant of the read |
| `peak_entries` | Highest retained count observed by this instance |

One `accepted` or `duplicates` decision counter advances per `is_unique()`
call. Reading statistics neither calls the clock nor performs cleanup, and an
earlier snapshot remains unchanged.

These detailed lifecycle statistics are available on the Python state object
for inspection and regression testing. They are not directly exposed by the
runtime statistics methods or `aismixerctl`; Campaign F's operator surface
reports separate processor and runtime metrics. See
[Runtime Observability](Runtime-Observability).

## Dispatch Boundary

Deduplication admission precedes exact output-byte construction and UDP
dispatch. A later dispatch failure does not roll back the entry, and multipart
dispatch is not transactional. Deduplication therefore describes processing
identity, not proof that every downstream datagram was received.

`nmea_sproxy` does not deduplicate. One proxy process forwards extracted
sentences from one local input to one configured output.

See also [State, Lifecycle, and Limits](State-Lifecycle-and-Limits),
[Routing Engine](Routing-Engine),
[Multipart NMEA Assembly](Multipart-NMEA-Assembly),
[TAG Handling](TAG-Handling), and [Roadmap](Roadmap).
