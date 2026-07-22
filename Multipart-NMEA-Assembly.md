# Multipart NMEA Assembly

AISMixer assembles multipart AIS NMEA sentences before deduplication and forwarding. Assembly operates on NMEA sentence text, not decoded AIS payload objects, and is neutral between `!AIVDM` and `!AIVDO`.

## Grouping

Multipart assembly is separated by ingress assembler identity. For plain UDP this identity is based on the observed remote source IP and port. For UDPSEC it follows the secure ingress peer identity supplied by the secure adapter.

The conceptual `AssemblyKey` is:

```text
assembler identity + NMEA sequential ID + channel + declared total
```

The sequential ID and channel are exact NMEA field strings, including a blank sequential ID. The current fragment ordinal selects an occupied slot within the group; it is not part of `AssemblyKey`.

TAG `g` is metadata for ingress/output grouping; it is not part of `AssemblyKey` or assembler identity.

## Completion

Any valid ordinal may open a group, and fragments may arrive fully out of order. Completion requires one unique fragment at every ordinal from `1` through the declared total. AISMixer then releases the NMEA fragment sentences in ordinal order into downstream output processing.

An exact sentence duplicate at an occupied ordinal is idempotent, although metadata on that arrival may still refine forwarding metadata selection. Different sentence content at an occupied ordinal is a conflict that invalidates the live generation; the conflicting arrival does not automatically seed a replacement generation.

AISMixer does not decode and merge the AIS payload into one replacement NMEA sentence. The original ordered NMEA fragment sentences are forwarded through TAG output and UDP egress.

Malformed fragment fields are rejected. Incomplete groups are not forwarded as complete messages. A generation is live while its age is less than the assembly timeout and expires when its age is greater than or equal to that timeout. Only new unique progress refreshes the timeout; duplicates do not.

## Blank Sequential IDs

Blank sequential IDs remain supported, including fully out-of-order arrival. Within one live TTL window, fragments from different physical transmissions that share the remaining assembly identity may form a synthetic logical group. TTL bounds this ambiguity but does not prove that the fragments have a common physical origin.

## Structured Outcomes

The public assembly result distinguishes `INVALID`, `SINGLE`, `PENDING`, `DUPLICATE`, `CONFLICT`, and `COMPLETE`. It also reports `discarded_keys` as a deterministically sorted tuple for generations discarded by the call. See the [Behavioural Contract](Behavioural-Contract) for exact lifecycle semantics.

## Routing Timing

When routing state is present, `forward_loop` captures one immutable routing snapshot per accepted string `IngressEvent`. If that snapshot contains a routing table, the source is matched once. Non-string events are ignored before this boundary and acquire no snapshot.

When a multipart group completes across multiple accepted string `IngressEvent` objects, the event that supplies the completing fragment determines output routing. If routing state is present, its captured snapshot and match apply; absent routing state or a snapshot with no table uses legacy broadcast behavior.

## Sentence Coverage Note

Direct AISMixer processing extracts both `!AIVDM` and `!AIVDO`; the forwarding path calls the shared extractor with `include_vdo=True`. Single-fragment and multipart `!AIVDO` share the normal event-level routing decision when configured, then proceed through extraction, assembly and metadata selection, deduplication, TAG construction, and forwarding. `nmea_sproxy` also accepts both sentence types.

## Downstream Order

```text
multipart completion
  -> global or target-scoped deduplication
  -> TAG output
  -> UDP egress
```

See also [Architecture](Architecture), [TAG Handling](TAG-Handling), [Deduplication](Deduplication), and [Behavioural Contract](Behavioural-Contract).
