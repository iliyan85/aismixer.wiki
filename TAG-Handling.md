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

## TAG c

When `c_preserve_ingress_c` is true and ingress TAG `c` contains valid numeric data, AISMixer preserves that timestamp in output.

When the option is false, missing, or invalid for the input, output uses server time.

## TAG g

TAG `g` is ingress and output group metadata. It is not the multipart assembler key.

For multipart output, AISMixer emits `part-total-group` metadata. A valid numeric ingress group ID may be preserved when `g_preserve_ingress_gid` is true. Otherwise AISMixer generates a numeric group ID.

`g_id_digits` controls generated group-ID length. `g_always_tag_single` controls whether single-sentence output receives `1-1-<gid>` group metadata.

## Sentence Coverage Note

Direct AISMixer processing and `nmea_sproxy` both accept `!AIVDM` and `!AIVDO`. Outbound TAG `s`, `c`, and `g` handling is the same for either sentence type.

See also [Multipart NMEA Assembly](Multipart-NMEA-Assembly), [Deduplication](Deduplication), and [Configuration](Configuration).
