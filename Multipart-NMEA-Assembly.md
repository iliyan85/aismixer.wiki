# Multipart NMEA Assembly

The `aismixer` service assembles multipart AIS NMEA sentences before
deduplication and forwarding. In the production path, fragment fields come from
an immutable `ParsedSentence`, and assembly enters through
`feed_parsed_outcome()`. The assembler does not split or reparse those fragment
fields.

The parsed entry point and the legacy string APIs `feed()` and `feed_outcome()`
converge on the same lifecycle implementation. The Python compatibility
assembler still materializes and stores exact extracted NMEA sentence strings,
not decoded AIS payload objects, and is not a bytes-native assembler. These
rules apply equally to `!AIVDM` and `!AIVDO`.

The assembler is the authoritative owner of fragment groups.
`PythonDataPlaneProcessor` separately owns multipart TAG context associated
with the assembler lifecycle. The canonical
[behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md)
remains normative for exact observable edge cases. Campaign A ordering,
duplicate, conflict, and timeout semantics and Campaign B limits, expiry,
reset, cleanup, and statistics remain unchanged.

## Exact Assembly Identity

The public identity is:

```python
AssemblyKey = tuple[str, str, str, int]  # source_identity, sequential_id, channel, declared_total
```

- `source_identity` is the assembler method's name for the ingress correlation
  identity. The runtime supplies `frame.assembler_key`: the plain UDP adapter
  builds it from the observed peer IP and port, and the UDPSEC adapter uses the
  authenticated session's assembly namespace.
- `sequential_id` is the exact NMEA field string, including an empty string.
- `channel` is the exact NMEA field string.
- `declared_total` is the total-fragment field parsed as an integer.

The current fragment ordinal selects a slot within the group; it is not another
key field. TAG `g`, including its group ID, part, and total, is metadata and is
not assembler identity.

The assembler key is also distinct from routing `source_id`. Plain UDP routing
may use an input ID, alias, or remote IP; UDPSEC routing uses the authenticated
station ID. Plain UDP multipart correlation is therefore peer-endpoint based.
UDPSEC correlation follows the session instead: fragments of one message still
assemble together when they arrive across an in-session key refresh or an
authenticated path migration. A re-handshake in which the same station
replaces its still-live session from the same address and port keeps the
namespace, so such a reconnect does not split an in-flight message. Fragments
from a session that has already ended (expiry, close, capacity eviction, nonce
exhaustion, or a mixer restart) are never combined with a new session's, and a
different authenticated station never joins another station's group.

## Defaults and Runtime Limits

| Setting | Python default | Current service wiring |
|---|---:|---|
| `timeout` | 1.0 second | 1.0 second |
| `max_fragments_per_group` | `None` | `None` |
| `max_pending_groups` | `None` | `None` |
| clock | `time.monotonic` | default monotonic clock |

Both limits may be `None` or a positive integer when constructing
`AIVDMAssembler`. They are not `aismixer` YAML configuration options. Current
service wiring therefore leaves fragment declarations and pending-group count
unbounded.

`max_fragments_per_group` is an admission limit on the declared total, not a
second fragment cache. `max_pending_groups` is one instance-wide cap shared by
all sources and assembly keys.

## State-Free and Rejected Input

Several outcomes occur before multipart state is touched:

- `INVALID`: the sentence does not provide parseable and structurally valid
  total/current fields, or the current ordinal is outside `1..total`.
- `SINGLE`: declared total and current ordinal are both `1`. The exact sentence
  is returned with `group_key=None`.
- `LIMIT_EXCEEDED`: a structurally valid multipart declaration exceeds an
  enabled `max_fragments_per_group`.

These paths do not create a group. The single-sentence fast path and
limit-exceeded path do not call the assembler clock or clean unrelated expired
groups. Invalid input is likewise isolated from live multipart state.

## Fragment Lifecycle

Any valid ordinal may open a group, and fragments may arrive fully out of
order.

### Unique progress

A new ordinal is retained and updates the group's progress time. Until every
ordinal is present, the outcome is `PENDING`.

### Exact duplicate

The same full sentence at an occupied ordinal produces `DUPLICATE`. It is
idempotent for assembly and does not refresh progress time. TAG metadata on
that arrival may still refine processor-owned `s`, `c`, or `g` context.

### Conflict

Different full sentence content at an occupied ordinal produces `CONFLICT`.
The whole live generation is removed. The conflicting arrival is not retained
as the first fragment of a replacement generation.

### Completion

`COMPLETE` requires exactly one unique fragment for every ordinal from `1`
through the declared total. The assembler removes the group and returns the
original extracted NMEA sentences in ordinal order.

The `aismixer` service does not decode and merge the payloads into one
replacement NMEA sentence. Downstream processing retains the ordered fragment
sentences:

```text
multipart completion
  -> one global or per-target deduplication decision
  -> outbound TAG rendering
  -> one exact immutable bytes payload per fragment
  -> sequential numeric UDP egress through send_to_ids()
```

Each completed fragment remains a separate `ProcessorOutput` in the ordered
`OutputBatch`. The complete multipart group is never concatenated into one
network payload.

## TTL and Cleanup

Progress time uses the local monotonic clock:

```text
live     while age < timeout
expired  when age >= timeout
```

Only accepted unique progress refreshes this time. An exact duplicate does not.
If the matching key has reached the boundary, that generation expires before
the current fragment is applied, so the arrival may open a fresh generation.

Cleanup is operation-driven rather than a background task. Multipart
operations can opportunistically remove expired groups; single, invalid, and
limit-exceeded traffic does not. A successful completion does not promise to
sweep every unrelated expired group.

## Capacity Admission

When `max_pending_groups` is enabled, it applies only when an arrival must
create a new group.

1. All groups expired at the current observation are removed first.
2. If capacity remains full, exactly one live group is evicted.
3. The victim is the minimum `(last_progress_at, AssemblyKey)`: least recent
   unique progress first, with key order as a deterministic timestamp
   tie-break.

Duplicates, unique progress in an existing group, conflict, and completion do
not require capacity admission and do not evict an unrelated live group.
Current service wiring does not enable this cap.

## Lifecycle Keys and TAG Context

Production `feed_parsed_outcome()` and legacy `feed_outcome()` return
`discarded_keys`, a deterministically sorted tuple of every group removed by
that call. It can include:

- an expired matching generation;
- groups removed by an opportunistic expiry pass;
- a conflicting generation;
- a capacity victim.

`PythonDataPlaneProcessor` owns three separate dictionaries for multipart TAG
`s`, `c`, and `g`, associated with the assembler lifecycle. It removes all
context for every discarded key before observing metadata on the current
arrival. This order prevents metadata from an expired, conflicting, or evicted
generation from leaking into a fresh generation with the same key.

Successful completion consumes its TAG context after processing, including
when no route matches or deduplication suppresses all output. If another caller
uses `cleanup_expired()` or `reset()`, that caller must similarly consume the
returned keys in any metadata state it owns.

## Reset and Statistics

`cleanup_expired(now=None)` returns removed keys in deterministic sorted order.
An explicit `now` avoids reading the injected clock.

`reset()` returns all pending keys in sorted order and clears the groups. Every
call, including an empty reset, increments `resets`. Removed groups increment
`reset_discarded`, not `expired` or `capacity_evicted`. Reset preserves timeout,
clock, limits, cumulative statistics, and historical peaks.

`stats()` returns an immutable `AssemblerStats` snapshot containing:

- outcome counts: `invalid`, `single`, `limit_exceeded`, `pending`,
  `duplicates`, `conflicts`, and `completed`;
- removal counts: `expired`, `capacity_evicted`, and `reset_discarded`;
- reset calls;
- current and peak group counts;
- current and peak fragment counts.

Exactly one outcome count advances when the shared lifecycle handles an
arrival, whether it enters through production `feed_parsed_outcome()` or the
legacy `feed_outcome()` or `feed()` APIs. Reading statistics neither observes
the clock nor performs cleanup, and an earlier snapshot remains unchanged.

## Blank Sequential IDs

Blank sequential IDs remain supported, including fully out-of-order arrival.
Within one live TTL window, fragments from different physical transmissions
that share the same assembler key, blank sequence, channel, and declared total
may form a synthetic logical group. TTL bounds this ambiguity but does not
prove a common physical origin.

## Routing Timing

After shared processing capacity becomes available, fan-in captures one
immutable routing snapshot for the frame. When its table is active,
orchestration calls `match_target_ids(frame.source_id)` once and constructs a
target-only `ProcessingSnapshot` containing the routing generation,
per-target deduplication mode, and ordered numeric egress IDs. The frame and
snapshot are bound into one `ProcessingWorkItem`. When no table is active, the
snapshot selects global deduplication and carries all numeric IDs from the
`Forwarder` registry. `PythonDataPlaneProcessor` receives no routing table and
performs no target-name matching. Every supported sentence parsed from the
bound frame shares the same processing snapshot. Invalid legacy events and
unsupported queue items are ignored before processing admission and snapshot
acquisition. A frame waiting for capacity can see a later routing update; an
admitted work item remains fixed.

For a group completed across several frames, the frame carrying the completing
fragment supplies the target-only `ProcessingSnapshot` used for completed
output. A replacement during an earlier pending generation can therefore
affect the later completing frame. A routing-state snapshot with table `None`
selects legacy global behavior.

See also [Architecture](Architecture),
[State, Lifecycle, and Limits](State-Lifecycle-and-Limits),
[TAG Handling](TAG-Handling), and [Deduplication](Deduplication).
