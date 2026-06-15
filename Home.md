# aismixer

`aismixer` is a Python service for receiving, processing, and forwarding AIS
NMEA 0183 streams. It is intended to help operators combine AIS data from
multiple sources while producing a cleaner, more consistent stream for
downstream consumers.

This wiki documents the current behavior of aismixer and separates it from
planned features and design ideas.

## What aismixer does

The current project scope includes:

- Receiving AIS NMEA 0183 data over UDP and secure UDP.
- Normalizing incoming NMEA sentences.
- Assembling multipart NMEA messages.
- Deduplicating repeated AIS messages.
- Handling NMEA TAG information.
- Forwarding processed data to configured outputs.

Exact behavior and configuration options are documented on the topic pages
linked below.

## Processing overview

```text
UDP / secure UDP inputs
          |
          v
  AIS NMEA processing
  - normalization
  - multipart assembly
  - deduplication
  - TAG handling
          |
          v
       Forwarding
```

This is a conceptual flow, not a guarantee of processing order. The order and
details of individual processing steps may depend on the active configuration.
See the dedicated pages for the documented behavior.

## Current and planned scope

### Current scope

The current documentation focuses on receiving, normalizing, assembling,
deduplicating, tagging, and forwarding AIS NMEA 0183 streams.

### Planned scope

A routing engine and zone-based routing are future capabilities. Pages that
describe them must be treated as roadmap or design documentation until the
features are implemented.

## Proposed table of contents

The following pages form the proposed structure of this wiki. Some links may
point to pages that have not been written yet.

### Getting started

- [[Quick Start|Quick-Start]]
- [[Configuration]]
- [[Inputs and Outputs|Inputs-and-Outputs]]

### Processing

- [[TAG Handling|TAG-Handling]]
- [[Deduplication]]
- [[Multipart NMEA Assembly|Multipart-NMEA-Assembly]]
- [[Secure UDP and nmea-sproxy|Secure-UDP-and-nmea-sproxy]]

### Design and roadmap

- [[Architecture]]
- [[Routing Engine|Routing-Engine]] _(planned)_
- [[Zones]] _(planned)_
- [[Roadmap]]

## Documentation status

This wiki is under active development. When a page discusses behavior that is
not yet implemented, it should identify that content explicitly as planned or
proposed.
