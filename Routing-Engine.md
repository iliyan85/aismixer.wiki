# Routing Engine

The `aismixer` routing engine maps internal source IDs to operator-facing named
egress targets through logical source zones and ordered route declarations.
Configuration, `RouteDefinition.to`, status, control responses, and CLI output
continue to use strings such as `udp:aishub`. Production processing and egress
use separate process-local numeric target IDs compiled from those names.

## Legacy Mode

Legacy mode is active when no routing table is installed:

- no active routing table;
- global deduplication;
- all configured UDP destinations represented by their numeric registry IDs;
- unnamed forwarders remain valid.

This is the default behavior when `routing:` is omitted or `routing: null` is used in the startup configuration.

## Routing Mode

Routing mode is active when a valid routing table is loaded at startup or installed through runtime control:

- string-facing named UDP route targets;
- internal `source_id`;
- ordered routes;
- immutable routing table with a compiled numeric target-only plan;
- target-scoped deduplication.

Route matching uses internal `source_id`. It does not use the emitted NMEA TAG `s`.

Unknown target names fail validation. Current route targets must reference
named UDP forwarders already available in the running process.

## External names and numeric egress identity

`Forwarder` owns one immutable destination tuple. Every configured destination
receives its dense zero-based position as a numeric egress ID, including
unnamed destinations that can participate only in legacy mode. The forwarder
also exposes an immutable mapping from each named target string to its numeric
ID.

Numeric IDs are process-local implementation values. They can change after
restart if destination declaration order changes and must not be written into
YAML, control requests, status tooling, or other external interfaces.

Before a routing candidate is installed, the `aismixer` service resolves every
target name through the forwarder's immutable mapping and compiles the complete
numeric target-only plan. Unknown names or any other compilation or replacement
failure leave the active routing snapshot unchanged.

Built-in UDP and UDPSEC producers supply immutable `IngressFrame` objects.
Legacy `IngressEvent` remains supported through one compatibility adapter when
its `raw_line` satisfies `isinstance(raw_line, str)`. Invalid compatibility
events and unsupported queue-item types are ignored before processing
admission, routing-snapshot acquisition, or matching.

When routing state is present, each fan-in reader first waits for shared
processing capacity. After capacity becomes available, admission captures one
immutable routing-state snapshot for the frame. If that snapshot contains an
active table, orchestration calls
`match_target_ids(frame.source_id)` exactly once. Production matching uses the
compiled source sets and numeric targets; it performs no target-name lookup and
returns no route names. Every accepted `!AIVDM` and `!AIVDO` sentence extracted
from the frame uses the same resolved target tuple; routing is not decided
separately for each sentence.

The processor receives a `ProcessingSnapshot` containing only the routing
generation, `PER_TARGET` deduplication mode, and resolved numeric target tuple.
It receives no `RoutingTable`, and the snapshot is not itself the compiled
routing program. The descriptive `RoutingTable.match()` compatibility API
remains string-facing; it is not the production hot path.

A frame still waiting for processing capacity has no captured routing state,
so a concurrent routing replacement can affect it. Admission binds the frame
and resolved snapshot into one immutable `ProcessingWorkItem`; an admitted
item remains fixed. Absent routing state, or a disabled snapshot with no table,
selects legacy broadcast mode and global deduplication through a `GLOBAL`
processor snapshot containing all numeric destination IDs. See the
[canonical behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md)
and
[Data Representation, Processor, and Runtime Boundary](Data-Representation-and-Processing-Boundary)
for the exact compatibility and snapshot boundaries.

## Canonical Identities

```text
udp:<input-id>
udp:<mapped-alias>
udp:<remote-ip>
udpsec:<authenticated-station-id>
udp:<forwarder-id>
```

Plain UDP input source identity prefers `udp_inputs[].id`, then UDP alias map,
then remote IP. UDPSEC source identity is based on the authenticated station
ID. Named UDP forwarders expose external target names such as `udp:aishub`.
These strings are not dense numeric egress IDs and are not TAG-sanitized
output labels.

## Logical Zones

Zones are logical sets of source IDs. They are not geographic AIS areas and do not inspect coordinates, MMSI, vessel type, payload content, or TAG metadata.

Supported operations:

| Operation | Meaning |
|---|---|
| `include` | Defines a zone directly from listed source IDs. |
| `union` | Combines source IDs from named operand zones. |
| `intersection` | Keeps source IDs present in every named operand zone. |
| `difference` | Starts with the first operand zone and removes source IDs from later operand zones. |

```yaml
routing:
  zones:
    fixed_udp:
      include:
        - udp:roof_receiver
        - udp:dock_gate

    secure_stations:
      include:
        - udpsec:rPiAIS002

    trusted_sources:
      union:
        - fixed_udp
        - secure_stations

    trusted_fixed_sources:
      intersection:
        - trusted_sources
        - fixed_udp

    public_without_secure:
      difference:
        - trusted_sources
        - secure_stations
```

Operands for `union`, `intersection`, and `difference` are zone names, not source IDs.

## Routes

Routes are evaluated in declaration order. Targets within each route retain
their declaration order. Multiple matching routes may contribute the same
target; the compiled numeric result retains its first occurrence only.

```yaml
routing:
  routes:
    - name: trusted_to_debug
      from_zone: trusted_sources
      to:
        - udp:local_debug

    - name: public_platforms
      from_zone: public_without_secure
      to:
        - udp:aishub
```

See the main repository examples:

- [config-routing.yaml](https://github.com/iliyan85/aismixer/blob/main/examples/config-routing.yaml)
- [config-routing-control.yaml](https://github.com/iliyan85/aismixer/blob/main/examples/config-routing-control.yaml)

The older [Routing Model](Routing-Model) page is retained as a stable inbound URL.

## Empty matches

With routing enabled, no matched target produces `PER_TARGET + ()`. Processing
still performs scanning, assembly, and multipart metadata lifecycle work, but
there is no global deduplication admission, the output builder is not invoked,
and the result is an empty `OutputBatch`.

This differs from `GLOBAL + ()`, where an empty forwarder registry still uses
global deduplication and may construct output with an explicit empty target
tuple, although no datagram is dispatched. See
[Processing and Routing Model](Data-Plane) and the
[normative behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md)
for the exact edge cases.
