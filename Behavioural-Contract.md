# Behavioural Contract

This page is an explanatory guide to the tested Python reference behaviour. The canonical document in the main repository is normative:

**[Read the normative behavioural contract in the main repository](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md)**

Future implementation changes must update the tests and the canonical contract together. A future native processor must be checked against the Python reference through differential tests; this page neither claims that such a processor exists nor defines its interface.

## Scope

The contract covers:

- ingress event acceptance;
- NMEA sentence extraction;
- multipart assembly;
- NMEA TAG metadata ownership;
- deduplication;
- routing snapshot boundaries; and
- forwarding and lifecycle cleanup.

It does not define AIS semantic decoding, vessel tracking, durable storage, analytics, spoof detection, geographic filtering, or a native ABI.

## Processing pipeline

```text
IngressEvent
    → event boundary
    → routing snapshot
    → NMEA extraction
    → multipart assembly
    → metadata selection
    → deduplication
    → UDP forwarding
```

When routing state is present, one accepted string event uses one immutable routing snapshot. Every accepted sentence extracted from that event uses the same snapshot and routing match.

## Ingress event boundary

`raw_line` enters processing only when `isinstance(raw_line, str)` is true, so subclasses of `str` are accepted. Non-string payloads are ignored before routing and extraction; in particular, the forwarding core does not decode `bytes`.

A malformed or rejected event does not stop the consumer. Later events continue to be processed. An accepted string containing no accepted AIS sentence still follows the event-level routing decision when configured and then produces no output.

## NMEA sentence extraction

The forwarding core processes supported AIS VDM and VDO sentence matches in input order. It requires the checksum-field syntax of `*` followed by two hexadecimal characters but does not recompute the NMEA checksum. A TAG block is associated with a sentence only when its closing backslash immediately precedes that sentence.

## Multipart assembly

The conceptual `AssemblyKey` is:

```text
assembler identity + sequential ID + channel + declared total
```

TAG `g` is metadata and is not part of assembly identity.

Any valid ordinal may open a live group, and fragments may arrive fully out of order. An exact duplicate at an occupied ordinal is idempotent, although metadata observed on that duplicate may still refine metadata selection. Different content at an occupied ordinal is a conflict that invalidates the live generation; the conflicting arrival does not become the start of a replacement generation.

Completion requires one unique fragment at every ordinal from `1` through the declared total. Output sentences are then ordered by their NMEA ordinals.

Assembly TTL expires exactly when age is greater than or equal to the timeout. Matching-key expiry is applied before the arriving fragment, which may then open a fresh generation. Only new unique progress refreshes the timeout; duplicate arrivals do not.

## Structured lifecycle outcomes

The public `AssemblyStatus` outcome model distinguishes these enum members, whose values are lowercase:

- `INVALID`: the input cannot enter a valid assembly lifecycle;
- `SINGLE`: a valid single-sentence message is ready for downstream processing;
- `PENDING`: a unique multipart fragment was accepted, but the group is incomplete;
- `DUPLICATE`: an exact sentence already occupies that ordinal;
- `CONFLICT`: different content occupied that ordinal, invalidating the generation; and
- `COMPLETE`: every required ordinal is present and ordered output is available.

The accompanying `discarded_keys` is a deterministically sorted tuple of all keys discarded by the call, including keys removed by an opportunistic expiry sweep. It lets forwarding metadata contexts follow assembler conflict and expiry boundaries without coupling them to assembler internals.

## Blank sequential-ID compatibility

Blank sequential IDs remain supported, including fully out-of-order assembly. This preserves compatibility but leaves an intentional ambiguity: different physical transmissions that share the remaining identity within one TTL window may form a synthetic logical group.

TTL bounds the correlation window; it does not prove that fragments share a physical origin. The ambiguity is not considered solved.

## NMEA TAG metadata

### TAG `s`

TAG `s` is output metadata and remains separate from the internal routing `source_id`. A non-empty `s` on the arrival that completes the multipart group takes precedence over an earlier cached value. When that completion arrival carries no `s`, an earlier eligible `s` may be reused.

The metadata context follows assembler conflict and expiry boundaries and is consumed on completion, including when no route matches or deduplication suppresses the output.

### TAG `c`

Valid ingress `c` values are non-empty and digit-only. Multipart selection retains the numerically minimum valid observation, independent of arrival order or which ordinal completes the group. A duplicate may lower that retained timestamp but cannot raise it.

When preservation is disabled or no valid value is available, output uses server time. Multipart `c:0` is preserved as `0`, while single-sentence `c:0` retains the compatibility behaviour of falling back to server time; this asymmetry is intentional.

### TAG `g`

Valid group-ID observations are non-empty and digit-only. They are compared as exact strings, so `001` and `1` are different. With preservation enabled, one distinct observed GID is preserved. No GID or conflicting GIDs cause one new group ID to be generated; disabling preservation also causes generation.

Metadata disagreement does not invalidate assembly and remains sticky within the live generation. One selected or generated output GID is reused across every emitted fragment of the completed group. TAG `g`, including its part and total fields, is not assembler identity, and its part and total are not checked against the NMEA fields.

## Group-atomic deduplication

A complete multipart message is deduplicated once as the ordinal-ordered tuple of its exact extracted sentence strings; ingress TAG metadata is not part of that key. An exact repeated tuple is suppressed atomically, while a group that differs in any one fragment is distinct and may be emitted in full.

Legacy mode uses one global deduplication scope. Routing mode gives each target its own scope, without an additional source-identity scope. A deduplication entry is live while its age is less than the TTL and expires when age is greater than or equal to the TTL; a rejected duplicate does not refresh its insertion time.

## Routing snapshot boundary

When routing state is present, the consumer captures one immutable routing snapshot for each accepted string event. All sentences extracted from that event use the same snapshot and match result, even if a concurrent routing replacement occurs; that replacement affects the next accepted string event.

A rejected non-string event acquires no snapshot. Absent routing state and disabled routing, including a snapshot with no table, use legacy broadcast behaviour and global deduplication.

## Completion and cleanup

Completed multipart metadata state is consumed even when no route matches or deduplication suppresses output. This keeps forwarding metadata contexts aligned with the assembler generation lifecycle.

Send-failure recovery was not redesigned. Fragments are sent sequentially, and transactional rollback, replay, or recovery after a partially sent multipart group is not guaranteed.

## Explicit limitations

- Blank sequential IDs retain cross-transmission ambiguity within the live TTL window.
- TAG `g` part and total fields are not assembler identity and are not checked against NMEA part and total.
- Direct legacy `cleanup_expired()` and `reset()` calls do not synchronize external forwarding metadata contexts.
- Upstream secure-ingress schema validation remains separate from the defensive forwarding boundary.
- Single-sentence and multipart `c:0` semantics are not unified.
- Multipart sending has no transactional recovery after partial delivery.
- Storage, analytics, AIS semantic decoding, geographic filtering, and spoof detection are outside this contract.

## Native conformance

A future native implementation should be differentially checked against the Python reference for:

- lifecycle statuses;
- discarded keys;
- ordered output sentences;
- TAG selection;
- deduplication decisions;
- routing targets; and
- explicit no-output cases.

This conformance requirement does not define a C or C++ interface or ABI.

## Canonical source

[Read the normative behavioural contract in the main repository](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md).

This Wiki summary was consolidated after Campaign A.
