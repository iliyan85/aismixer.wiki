# Deduplication

Deduplication is near-real-time stream suppression. It is in-memory only; it is not persistent storage and does not provide long-term replay history.

AISMixer applies deduplication after multipart completion and before outbound TAG construction.

Both `!AIVDM` and `!AIVDO` sentences enter deduplication through the same direct AISMixer pipeline after extraction and any required multipart assembly.

## Logical Keys

A single-sentence message uses its exact extracted NMEA sentence string as the logical key.

A completed multipart message uses one ordinal-ordered tuple of its exact extracted NMEA sentence strings. Deduplication checks that tuple once before fragment emission: an exact repeated tuple is suppressed in full, while a tuple that differs in any fragment is distinct and may be emitted in full. Ingress TAG metadata is not part of either logical key.

## Legacy Broadcast Mode

Legacy broadcast mode uses one global deduplication scope.

A repeated single-sentence message or completed multipart group is forwarded once to the broadcast output set during the active TTL window. Unnamed forwarders remain valid in legacy broadcast mode.

## Routing Mode

Routing mode uses one deduplication scope per `target_id`.

The same logical message may be delivered once to `udp:aishub` and once to `udp:local_debug`. Overlapping routes to the same target do not cause duplicate delivery to that target. Ingress source identity does not create an additional deduplication scope for a target.

Matched target IDs come from the routing decision captured for the accepted string `IngressEvent`. Deduplication does not perform a new routing lookup.

## Boundaries

A deduplication entry is live while its age is less than the TTL and expires when its age is greater than or equal to the TTL. Rejecting a duplicate does not refresh the entry's insertion time.

Deduplication compares logical message identity in an in-memory TTL cache. It does not decode vessel positions, compare payloads semantically, detect spoofing, or provide durable history.

`nmea_sproxy` does not deduplicate. It forwards extracted sentences from one local input to one configured output.

See also [Routing Engine](Routing-Engine), [Multipart NMEA Assembly](Multipart-NMEA-Assembly), [Behavioural Contract](Behavioural-Contract), and [Roadmap](Roadmap).
