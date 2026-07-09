# Deduplication

Deduplication is near-real-time stream suppression. It is in-memory only; it is not persistent storage and does not provide long-term replay history.

AISMixer applies deduplication after multipart completion and before outbound TAG construction.

Both `!AIVDM` and `!AIVDO` sentences enter deduplication through the same direct AISMixer pipeline after extraction and any required multipart assembly.

## Legacy Broadcast Mode

Legacy broadcast mode uses one global deduplication scope.

A repeated sentence is forwarded once to the broadcast output set during the active TTL window. Unnamed forwarders remain valid in legacy broadcast mode.

## Routing Mode

Routing mode uses one deduplication scope per `target_id`.

The same sentence may be delivered once to `udp:aishub` and once to `udp:local_debug`. Overlapping routes to the same target do not cause duplicate delivery to that target.

Matched target IDs come from the routing decision captured for the `IngressEvent`. Deduplication does not perform a new routing lookup.

## Boundaries

Deduplication compares output sentence identity in an in-memory TTL cache. It does not decode vessel positions, compare payloads semantically, detect spoofing, or provide durable history.

`nmea_sproxy` does not deduplicate. It forwards extracted sentences from one local input to one configured output.

See also [Routing Engine](Routing-Engine), [Multipart NMEA Assembly](Multipart-NMEA-Assembly), and [Roadmap](Roadmap).
