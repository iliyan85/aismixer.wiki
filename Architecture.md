# Architecture

This page will describe the verified high-level architecture of aismixer.

## Current conceptual view

```text
UDP / secure UDP inputs
          |
          v
  AIS NMEA processing
          |
          v
       Forwarding
```

AIS NMEA processing includes normalization, multipart assembly,
deduplication, and TAG handling. This conceptual view does not define internal
components or processing order.

## Current implementation

TODO: Document verified components, responsibilities, and data flow.

## Planned design

The future design may include a routing engine and zone-based routing. See
[[Routing Engine|Routing-Engine]] and [[Roadmap]].

See [[Home]].
