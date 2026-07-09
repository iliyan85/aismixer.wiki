# Multipart NMEA Assembly

AISMixer assembles multipart AIS NMEA sentences before deduplication and forwarding. Assembly operates on NMEA sentence text, not decoded AIS payload objects, and is neutral between `!AIVDM` and `!AIVDO`.

## Grouping

Multipart assembly is separated by ingress assembler identity. For plain UDP this identity is based on the observed remote source IP and port. For UDPSEC it follows the secure ingress peer identity supplied by the secure adapter.

Within that ingress assembler identity, grouping uses NMEA fragment fields:

- total fragment count;
- current fragment number;
- sequential message ID;
- radio channel.

TAG `g` is not the assembler key. TAG `g` is metadata for ingress/output grouping.

## Completion

Fragments are buffered until a complete group is available. When all fragments arrive, AISMixer releases the ordered NMEA fragment sentences into downstream output processing.

AISMixer does not decode and merge the AIS payload into one replacement NMEA sentence. The original ordered NMEA fragment sentences are forwarded through TAG output and UDP egress.

Malformed fragment fields are rejected. Incomplete groups are not forwarded as complete messages. Expired fragment state is cleaned by assembler timeout behavior.

## Routing Timing

`forward_loop` captures one routing snapshot and source match per `IngressEvent`.

When a multipart group completes across multiple `IngressEvent` objects, output uses the routing snapshot and matched target IDs captured for the event that supplies the completing fragment.

## Sentence Coverage Note

Direct AISMixer processing extracts both `!AIVDM` and `!AIVDO`; the forwarding path calls the shared extractor with `include_vdo=True`. Single-fragment and multipart `!AIVDO` pass through the normal assembly, deduplication, TAG, routing, and forwarding pipeline. `nmea_sproxy` also accepts both sentence types.

## Downstream Order

```text
multipart completion
  -> global or target-scoped deduplication
  -> TAG output
  -> UDP egress
```

See also [Architecture](Architecture), [TAG Handling](TAG-Handling), and [Deduplication](Deduplication).
