# Data Plane

The data plane is the runtime path that turns transport input into tagged and deduplicated NMEA output.

For secure station ingress details, see [UDPSEC and nmea_sproxy](UDPSEC-and-nmea_sproxy).

```text
Event-level processing:

transport ingress
  -> IngressEvent
  -> RoutingState snapshot capture
  -> source_id matching
  -> matched target IDs, or legacy broadcast

Sentence-level processing for that event:

sentence extraction and TAG parsing
  -> multipart assembly
  -> global or target-scoped deduplication
  -> TAG output
  -> UDP egress
```

## Event Path

1. Transport ingress receives plain UDP or authenticated UDPSEC traffic.
2. The adapter builds an `IngressEvent` with an internal `source_id`, a stable `assembler_key`, optional TAG `s` aliasing data, the remote IP when available, and the raw line.
3. `forward_loop` captures the current `RoutingState` snapshot once for the `IngressEvent`.
4. If routing is enabled in that snapshot, AISMixer matches `IngressEvent.source_id` once and records the matched target IDs for the event. If routing is disabled, the event stays in legacy broadcast mode.
5. AISMixer extracts AIS NMEA `!AIVDM`/`!AIVDO` sentences and reads any immediately preceding TAG block. See [TAG Handling](TAG-Handling).
6. TAG `s`, `c`, and `g` values are considered for output metadata.
7. Multipart sentences are assembled before output. See [Multipart NMEA Assembly](Multipart-NMEA-Assembly).
8. [Deduplication](Deduplication) is applied globally in legacy mode, or per matched target ID in routing mode.
9. AISMixer writes its output TAG block and sends the result to UDP egress targets.

## Legacy Broadcast Mode

Legacy broadcast mode is active when no compiled routing table is installed.

In this mode, deduplication is global. Each accepted output sentence is sent to every configured UDP forwarder, including forwarders without an `id`.

## Routing Mode

Routing mode is active when a valid routing table is installed at startup or through runtime control.

In this mode, AISMixer matches `IngressEvent.source_id` against logical source zones once per event. Matching routes produce an ordered set of target IDs, and output is sent only to those named targets.

Deduplication is target-scoped in routing mode. It uses the matched target IDs from the event-level routing decision. The same sentence may be sent once to `udp:aishub` and once to `udp:local_debug`, while overlapping routes to the same target produce only one send during the deduplication TTL.

## Routing Snapshot Timing

`forward_loop` reads one immutable routing snapshot for each `IngressEvent`. It does not perform a new `RoutingState` lookup for every extracted sentence. Runtime updates affect events pulled after the replacement, not an event that already captured a snapshot.

## Multipart Behavior

Multipart assembly can span ingress events from the same assembler identity. For plain UDP, the assembler identity is based on the observed source IP and port. For UDPSEC, it follows the secure ingress identity supplied by the secure adapter.

When fragments complete across multiple IngressEvent objects, the assembled output uses the routing snapshot and matched target IDs captured for the event that supplies the completing fragment.

The assembler key is not TAG `g`. TAG `g` is ingress/output metadata for grouped NMEA output. Assembly uses NMEA fragment fields together with the ingress assembler identity.

Incomplete or malformed multipart input is not forwarded as a complete message. Expired fragment state is cleaned by the assembler timeout.

## Egress

Current egress is UDP only. Named UDP forwarders become routeable target IDs such as `udp:aishub`; unnamed forwarders are usable in legacy broadcast mode but cannot be referenced by routes.
