# Data Plane

This older page is retained for wiki history and inbound links. The current data-plane documentation is split across:

- [Architecture](Architecture)
- [Inputs and Outputs](Inputs-and-Outputs)
- [Multipart NMEA Assembly](Multipart-NMEA-Assembly)
- [Deduplication](Deduplication)
- [TAG Handling](TAG-Handling)
- [Routing Engine](Routing-Engine)

Current summary: AISMixer receives direct UDP or UDPSEC input, builds an `IngressEvent`, captures one immutable routing snapshot per event, extracts `!AIVDM` and `!AIVDO` sentences, assembles multipart groups, applies global or target-scoped deduplication, writes TAG metadata, and forwards accepted output to UDP destinations.
