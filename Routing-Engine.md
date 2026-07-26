# Routing Engine

AISMixer routing maps internal source IDs to named egress target IDs through logical source zones and ordered route declarations.

## Legacy Mode

Legacy mode is active when no routing table is installed:

- no active routing table;
- global deduplication;
- broadcast to all configured UDP forwarders;
- unnamed forwarders remain valid.

This is the default behavior when `routing:` is omitted or `routing: null` is used in the startup configuration.

## Routing Mode

Routing mode is active when a valid routing table is loaded at startup or installed through runtime control:

- named UDP targets;
- internal `source_id`;
- internal `target_id`;
- ordered routes;
- immutable routing table;
- target-scoped deduplication.

Route matching uses internal `source_id`. It does not use the emitted NMEA TAG `s`.

Unknown target IDs fail validation. Current route targets must reference named UDP forwarders already available in the running process.

Built-in UDP and UDPSEC producers supply immutable `IngressFrame` objects.
Legacy `IngressEvent` remains supported through one compatibility adapter when
its `raw_line` satisfies `isinstance(raw_line, str)`. Invalid compatibility
events and unsupported queue-item types are ignored before any routing snapshot
or match.

When routing state is present, the processor stage captures one immutable
routing snapshot for each accepted frame before processor invocation. If that
snapshot contains an active table, `PythonDataPlaneProcessor` matches
`frame.source_id` exactly once. Every accepted `!AIVDM` and `!AIVDO` sentence
extracted from the frame uses the same snapshot and match result; routing is
not decided separately for each sentence.

A concurrent routing replacement affects the next accepted frame to reach this
boundary, not a frame already being processed. Absent routing state, or a
disabled snapshot with no table, selects legacy broadcast mode and global
deduplication. See the [Behavioural Contract](Behavioural-Contract) and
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

Plain UDP input source identity prefers `udp_inputs[].id`, then UDP alias map, then remote IP. UDPSEC source identity is based on the authenticated station ID. Named UDP forwarders become target IDs such as `udp:aishub`.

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

Routes are evaluated in declaration order. Multiple matching routes may contribute target IDs. Repeated targets are deduplicated by first occurrence.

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
