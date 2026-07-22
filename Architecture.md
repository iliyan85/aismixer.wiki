# Architecture

AISMixer currently runs as a single Python service process with a continuously running data plane and an optional local control plane.

Coordinator processes, dedicated ingress workers, dedicated egress workers, multiprocessing, and IPC routing synchronization are planned architecture work. They are not implemented in the current runtime.

## Data Plane

```text
plain UDP sockets          UDPSEC listener
      |                         |
      v                         v
 UDP ingress adapter      UDPSEC ingress adapter
      |                         |
      +----------+--------------+
                 |
            IngressEvent
                 |
     accepted-string event boundary
                 |
 immutable routing snapshot when state is present
                 |
   one source_id match when a table is active
                 |
    NMEA extraction and TAG parsing
                 |
 multipart NMEA assembly and metadata selection
                 |
   global or target-scoped deduplication
                 |
       outbound TAG construction
                 |
            UDP forwarding
```

Direct AISMixer ingress adapters are plain UDP over IPv4/IPv6 and authenticated UDPSEC. `nmea_sproxy` serial input is station-side behavior, not a direct AISMixer input adapter.

Each adapter creates an internal `IngressEvent` carrying:

- `kind`, such as `udp` or `sec`;
- internal `source_id`;
- optional alias used for emitted TAG `s`;
- remote IP when available;
- stable `assembler_key`;
- raw input line.

Plain UDP source identity is derived from configured input ID, UDP alias map, or remote IP. UDPSEC source identity is derived from the authenticated station ID.

## Routing Snapshot Timing

An `IngressEvent` enters processing only when `isinstance(raw_line, str)` is true. Non-string events stop at this boundary before routing and extraction.

When routing state is present, `forward_loop` captures one immutable routing snapshot per accepted string event. If that snapshot contains an active routing table, the event's internal `source_id` is matched once. Every sentence extracted from the event uses the same snapshot and match result.

Absent routing state, or a disabled snapshot with no table, uses legacy broadcast behavior. A concurrent runtime replacement affects the next accepted string event to reach the boundary; it does not change an event already being processed, and intervening rejected non-string events acquire no snapshot.

See the [Behavioural Contract](Behavioural-Contract) for the exact event and routing snapshot semantics.

## Legacy And Routing Modes

Legacy mode is active when no compiled routing table is installed. It uses one global deduplication scope and broadcasts accepted output to all configured UDP forwarders, including unnamed forwarders.

Routing mode is active when a valid routing table is installed at startup or through runtime control. It uses named target IDs, ordered routes, and per-target deduplication.

## NMEA And TAG Flow

AISMixer reads `!AIVDM` and `!AIVDO` sentences, parses an immediately preceding TAG block when present, assembles multipart groups by ingress assembler identity plus NMEA fragment fields, deduplicates accepted output, and writes outbound TAG `s`, `c`, and `g`.

`TAG g` is metadata. It is not the multipart assembler key. Emitted TAG `s` is output metadata. It is separate from routing `source_id`.

The direct forwarding path calls the shared extractor with `include_vdo=True`, so single-fragment and multipart `!AIVDO` follow the same event-level routing decision, extraction, assembly, metadata selection, deduplication, outbound TAG construction, and forwarding pipeline as `!AIVDM`. `nmea_sproxy` also extracts both `!AIVDM` and `!AIVDO` before forwarding to AISMixer or trusted plain UDP output.

## Control Plane

The control plane is disabled by default. When enabled, it uses a POSIX Unix-domain socket and newline-delimited JSON requests for:

- `routing.status`;
- `routing.replace`;
- `routing.disable`.

The control service compiles and validates a full candidate routing section before atomically replacing the process-local immutable snapshot.

## Boundaries

Runtime routing updates do not dynamically create or remove ingress adapters or egress adapters. Target validation is against the named forwarders already available in the running process.

Routing state is process-local. It is not synchronized across processes and it disappears after restart unless the same routing table is present in the startup configuration.
