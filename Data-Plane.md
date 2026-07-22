# Data Plane

This older page is retained for wiki history and inbound links. The current data-plane documentation is split across:

- [Architecture](Architecture)
- [Inputs and Outputs](Inputs-and-Outputs)
- [Multipart NMEA Assembly](Multipart-NMEA-Assembly)
- [Deduplication](Deduplication)
- [TAG Handling](TAG-Handling)
- [Routing Engine](Routing-Engine)

Current data-plane sequence:

```text
queue retrieval
    → accepted-string boundary
    → optional routing snapshot and one source match
    → NMEA extraction
    → multipart assembly
    → metadata selection
    → deduplication
    → forwarding
```

The optional routing snapshot is captured only when routing state is present, and the source match occurs only when that snapshot contains an active table. Without routing state, or with a disabled table, processing uses legacy broadcast behavior and global deduplication. A non-string `raw_line` stops at the event boundary before routing and extraction.

All accepted sentences extracted from one event share the same event-level routing decision. An ordinary string containing no accepted AIS sentence may still pass that decision when routing is configured and then produce no output. See the [Behavioural Contract](Behavioural-Contract) for the exact processing semantics.
