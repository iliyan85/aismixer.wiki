# TAG Handling

The `aismixer` service reads an NMEA TAG block only when its closing backslash
immediately precedes an extracted AIS sentence. It requires the sentence
checksum-field shape, but it does not recompute the NMEA checksum or validate
the ingress TAG checksum.

Current output-related fields are TAG `s`, `c`, and `g`. TAG metadata is not
routing identity, multipart assembler identity, or part of the deduplication
key. The
[canonical behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md)
remains normative for exact compatibility cases.

## Campaign C Representation Boundary

Campaign C changed the internal representation without changing the ownership
or selection rules below. Each associated TAG block is parsed once into the
sentence's immutable `ParsedSentence` metadata. `PythonDataPlaneProcessor` uses
those parsed values instead of reparsing the frame for every accepted sentence.

The parsed representation keeps compatibility distinctions explicit:

- an absent TAG `s` field is distinct from an explicitly empty `s:`;
- exact TAG `c` text is retained separately from its optional integer timestamp
  candidate, so malformed `c:²` remains visible as text but has no integer
  candidate and cannot terminate the synchronous processor call; and
- structural TAG `g` parsing is distinct from determining whether its group ID
  is a preservable candidate.

For a legacy `IngressEvent`, the leading-event TAG `s` fallback is preserved
through one bounded parse of the resulting frame. After that compatibility
step, direct frames and legacy events use the same parse-once path.

## Ownership Boundary

The assembler owns fragment groups. The long-lived
`PythonDataPlaneProcessor` separately owns three process-local multipart
context dictionaries:

| Context | Identity | Selection role | Independent clock or capacity |
|---|---|---|---|
| TAG `s` | Exact `AssemblyKey` | Earlier ingress source-label candidate | None |
| TAG `c` | Exact `AssemblyKey` | Minimum valid ingress timestamp | None |
| TAG `g` | Exact `AssemblyKey` | Set of distinct valid ingress group IDs | None |

These dictionaries do not have independent TTL timers. Their lifetime follows
the assembler generation.

For every assembly outcome, `PythonDataPlaneProcessor` first removes `s`, `c`,
and `g` context for every key in `discarded_keys`. Only then may the current
arrival establish metadata for a fresh generation. This ordering prevents
stale metadata from surviving:

- matching-key expiry;
- an opportunistic expiry pass;
- fragment conflict;
- group-capacity eviction.

Only the reported keys are cleared; unrelated live groups retain their context.
Successful completion consumes all three contexts after processing, including
a completion with no matching route or one suppressed by deduplication.

The normal runtime does not reset the assembler owned by its processor. If
another caller invokes assembler `cleanup_expired()` or `reset()`, that caller
is responsible for applying the returned keys to any metadata context it owns.

## TAG `s`: Output Source Label

The emitted TAG `s` value is selected in this order:

1. non-empty global `station_id`;
2. configured input identity or alias:
   - UDP input ID;
   - UDP alias-map value;
   - UDPSEC listener alias or authenticated station name;
3. ingress TAG `s`;
4. remote-IP fallback.

The chosen value is stripped, characters outside `[A-Za-z0-9_]` become `_`,
and output is limited to 15 characters.

Routing does not use this value. Routing matches the opaque internal
`frame.source_id` described in [Routing Engine](Routing-Engine). Routing
IDs are not TAG-sanitized or truncated, and an authenticated UDPSEC station ID
remains separate from any emitted label.

For multipart input:

- an earlier-fragment `s` is cached only while the group is pending or receives
  an exact duplicate, and only when the same arrival has a structurally
  recognized TAG `g`;
- a non-empty `s` on the arrival that completes the group overrides an earlier
  cached value;
- if completion has no non-empty `s`, the eligible cached value becomes the
  ingress candidate. The global station and configured input-alias priorities
  still apply before that candidate.

TAG-g structural recognition for this cache rule does not prove that TAG-g
part and total agree with the NMEA fragment fields.

## TAG `c`: Timestamp

`c_preserve_ingress_c` defaults to `true`.

`ParsedSentence` retains the exact ingress `c` text separately from an optional
integer timestamp candidate. A candidate must be non-empty, satisfy the
established digit-only check, and convert successfully to an integer. Thus
`c:²` remains available as exact text but has no integer candidate.

For a multipart generation, the `aismixer` service retains the numeric minimum
of the valid integer candidates:

- selection is independent of arrival order;
- the ordinal that completes the group has no special timestamp priority;
- an exact duplicate may lower the minimum but cannot raise it.

If preservation is disabled, or no valid candidate was observed, output uses
server wall time.

There is one intentional compatibility difference:

- single-sentence `c:0` uses the existing server-time fallback;
- multipart `c:0` is preserved and emitted as `0`.

Conflict, expiry, or capacity removal discards the group timestamp context.
Normal completion consumes it even when no output is sent.

## TAG `g`: Output Group Metadata

TAG `g` has the form:

```text
part-total-group_id
```

It is ingress/output metadata, not `AssemblyKey`. Its ingress part and total
fields are not promoted into assembler identity and are not checked against
the NMEA ordinal or declared total.

The current defaults are:

```yaml
g_preserve_ingress_gid: true
g_id_digits: 18
g_always_tag_single: false
```

An ingress group-ID candidate must be non-empty and digit-only. Agreement uses
exact string equality: `001` and `1` are distinct observations.

With preservation enabled:

- exactly one distinct observed group ID is preserved;
- no observation causes a new ID to be generated;
- two or more distinct observations cause a new ID to be generated.

Disagreement is sticky for the live assembler generation but does not
invalidate NMEA assembly. With preservation disabled, a new numeric ID is
always selected. Generation occurs once for the completed logical group, and
all emitted fragments use the same ID.

`g_id_digits` controls the fixed generated length.
`g_always_tag_single: true` adds `1-1-<group_id>` to single-sentence output;
with the default `false`, single output has no TAG `g`.

## Outbound Rendering

For a multipart group:

| Fragment | Emitted TAG fields |
|---|---|
| First fragment | `c`, `s`, `g` |
| Continuation fragments | `g` only |

For ordinary single-sentence output, the TAG contains `c` and `s`, plus `g`
only when `g_always_tag_single` is enabled. The `aismixer` service calculates a
new checksum for each emitted TAG block and appends the original extracted NMEA
sentence.

Deduplication uses the clean logical sentence or ordered sentence tuple, not
the rendered TAG fields. A multipart dedup decision is made once before any
fragment is emitted.

`aismixer` accepts both `!AIVDM` and `!AIVDO` directly, as does `nmea_sproxy`.
Outbound `s`, `c`, and `g` policy is the same for either family.

See also [State, Lifecycle, and Limits](State-Lifecycle-and-Limits),
[Multipart NMEA Assembly](Multipart-NMEA-Assembly),
[Deduplication](Deduplication), and
[Configuration](Configuration).
