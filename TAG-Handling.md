# TAG Handling

AISMixer reads an NMEA TAG block only when it appears immediately before an extracted AIS sentence. TAG metadata is handled separately from internal routing identity.

Current output-related TAG fields are `s`, `c`, and `g`.

## TAG s

The emitted TAG `s` value is selected by priority:

1. non-empty global `station_id`;
2. input alias information from UDP input ID, UDP alias map, or authenticated UDPSEC station/listener metadata;
3. ingress TAG `s` when no stronger alias applies;
4. remote IP fallback where available.

The emitted value is sanitized to TAG-safe characters and truncated to the implemented limit.

Routing does not use emitted TAG `s`. Routing uses the internal `source_id` described in [Routing Engine](Routing-Engine). A routing identity such as `udp:station/name with spaces` is not sanitized or truncated as a TAG `s` value.

For multipart input, a non-empty TAG `s` on the arrival that completes the group takes precedence over an earlier cached value. When the completion arrival has no non-empty `s`, an eligible earlier value may be reused. Multipart metadata state follows the assembler lifecycle: it is discarded on conflict or expiry and consumed on completion, including completion with no matching route or output suppressed by deduplication.

## TAG c

Valid ingress TAG `c` values are non-empty and digit-only. For multipart input, AISMixer retains the numerically minimum valid observation, regardless of arrival order or which ordinal completes the group. An exact duplicate may lower the retained value but cannot raise it.

With `c_preserve_ingress_c` enabled, a valid single-sentence value is preserved except that `c:0` retains the server-time fallback. Multipart `c:0` is preserved as `0`. When preservation is disabled or no valid value was observed, output uses server time. This single/multipart difference is intentional compatibility behavior.

## TAG g

TAG `g` is ingress and output group metadata. It and its part and total fields are not multipart assembler identity, and those fields are not checked against the NMEA part and total.

For multipart output, AISMixer emits `part-total-group` metadata. Valid observed group IDs are non-empty and digit-only, and agreement uses exact string equality: `001` and `1` conflict. When `g_preserve_ingress_gid` is true, one distinct observed group ID is preserved; no observation or conflicting observations cause one new group ID to be generated. A conflict remains sticky for that assembler generation but does not invalidate NMEA assembly. With preservation disabled, a new group ID is always generated. One selected or generated ID is used for the full output group.

`g_id_digits` controls generated group-ID length. `g_always_tag_single` controls whether single-sentence output receives `1-1-<gid>` group metadata.

## Sentence Coverage Note

Direct AISMixer processing and `nmea_sproxy` both accept `!AIVDM` and `!AIVDO`. Outbound TAG `s`, `c`, and `g` handling is the same for either sentence type.

See also [Multipart NMEA Assembly](Multipart-NMEA-Assembly), [Deduplication](Deduplication), [Configuration](Configuration), and the [Behavioural Contract](Behavioural-Contract) for exact multipart metadata rules.
