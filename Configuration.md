# Configuration

The `aismixer` service loads `/etc/aismixer/config.yaml` when it exists. Otherwise it loads `config.yaml` in the current working directory.

The examples in the main repository are inactive until copied or adapted by an operator:

- [Examples guide](https://github.com/iliyan85/aismixer/blob/main/examples/README.md)
- [config-routing.yaml](https://github.com/iliyan85/aismixer/blob/main/examples/config-routing.yaml)
- [config-routing-control.yaml](https://github.com/iliyan85/aismixer/blob/main/examples/config-routing-control.yaml)
- [routing-update.yaml](https://github.com/iliyan85/aismixer/blob/main/examples/routing-update.yaml)

## Top-Level Options

| Key | Purpose |
|---|---|
| `station_id` | Preferred emitted TAG `s` label when non-empty. Separate from routing `source_id`. |
| `debug` | Enables traffic-proportional debug printing; the shipped default is `false`. The sparse `Runtime:` status line is printed regardless. |
| `udp_inputs` | Direct plain UDP listeners. |
| `sec_inputs` | Direct UDPSEC listeners. |
| `forwarders` | UDP output destinations. |
| `udp_alias_map_file` | Optional UDP remote-IP to alias map. |
| `g_preserve_ingress_gid` | Preserve valid ingress TAG `g` group ID when possible. |
| `g_id_digits` | Digit count for generated numeric TAG `g` IDs; a plain integer from 1 to 32. |
| `g_always_tag_single` | Emit TAG `g` on single-sentence output when true. |
| `c_preserve_ingress_c` | Controls ingress TAG `c` preservation; single-sentence and multipart semantics differ. |
| `routing` | Optional static routing table. |
| `control` | Optional runtime control configuration. |

## Limits that are not YAML settings

The Python reference state objects support constructor arguments named `max_entries`, `max_fragments_per_group`, and `max_pending_groups`. The current service constructs those objects with their `None` defaults and exposes no YAML keys for them.

UDPSEC handshake-replay, pending-session, active-session, per-epoch nonce
ledger, key-epoch, and migration-path bounds are hard production defaults (see
[UDPSECv2: bounded mixer state](UDPSECv2#bounded-mixer-state)); they are also
not operator YAML tuning keys.

The deployed `aismixer` runtime likewise uses code-level queue defaults rather
than YAML settings: 1024 items for each private ingress queue, 1024 items for
shared processing admission, and one batch for the egress handoff. These are
item capacities, not byte limits. See [Architecture Overview](Architecture)
and [Runtime Observability](Runtime-Observability).

See [State, Lifecycle, and Limits](State-Lifecycle-and-Limits) before embedding these objects programmatically.

## TAG c Preservation

Valid ingress TAG `c` values are non-empty and digit-only. When `c_preserve_ingress_c` is enabled, a valid non-zero value may be preserved for a single-sentence AIS message; single-sentence `c:0` retains the server-time compatibility fallback.

For a multipart group, `aismixer` selects the numerically minimum valid TAG `c` observed during the live assembler generation, independently of arrival order and completion ordinal. Multipart `c:0` is preserved as `0`. When preservation is disabled or no valid value is available, output uses server time. The single/multipart `c:0` difference is intentional compatibility behavior.

See [TAG Handling](TAG-Handling) and the canonical
[behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md)
for the exact rules.

## UDP Inputs

```yaml
udp_inputs:
  - id: roof_receiver
    listen_ip: "0.0.0.0"
    listen_port: 17778
    allow_from:
      - 192.0.2.15
```

`id` is optional. A non-empty `id` becomes the preferred UDP source identity: `udp:<id>`.

Omitted `allow_from` means no application ACL. `allow_from: []` denies all packets. `allow_from: null` is invalid.

## UDPSEC Inputs

```yaml
sec_inputs:
  - id: secure_listener_alias
    listen_ip: "::"
    listen_port: 17779
    allow_from:
      - 2001:db8:42::/64
```

UDPSEC routing identity comes from the authenticated station ID, not from `sec_inputs[].id`.

`sec_inputs` configures the listener and its network policy. It does not select
a protocol version, handshake variant, or cryptographic algorithm, and no
mixer setting enables or tunes key-epoch refresh, path migration, or their
bounds; refresh is requested by stations through `session_refresh_interval`.
The current listener implements [UDPSECv2](UDPSECv2).

Configuring `sec_inputs` also makes the mixer prepare its UDPSEC server
identity at startup: an absent key pair is generated, a valid pair is kept,
and partial or mismatched material stops startup. On a mobile deployment,
remember that `allow_from` also limits where a session can migrate or
re-establish (see [Security Model](Security-Model#network-policy-layering)).

## Forwarders

```yaml
forwarders:
  - id: aishub
    host: 192.0.2.20
    port: 10110
    source_ip: 192.0.2.15
```

Named forwarders create operator-facing target names such as `udp:aishub`.
Unnamed forwarders are valid only in legacy broadcast mode. Numeric egress
target IDs are assigned internally and are not configuration values.

Omitted `source_ip` lets the operating system select the source address. `source_ip` must be a literal IP address; `null`, hostnames, and CIDR values are invalid.

## UDP Alias Map

`udp_alias_map_file` can point to an IP-to-alias map. Supported shapes include:

```yaml
udp_alias_map:
  - ip: "192.0.2.10"
    id: "roof_receiver"
```

or:

```yaml
192.0.2.10: roof_receiver
```

The alias can affect UDP `source_id` and TAG `s` selection when no stronger configured identity applies.

## Routing

Omitted `routing` or `routing: null` means legacy broadcast mode.

```yaml
routing:
  zones:
    fixed_udp:
      include:
        - udp:roof_receiver
  routes:
    - name: fixed_to_aishub
      from_zone: fixed_udp
      to:
        - udp:aishub
```

`routing` must contain only `zones` and `routes`. Unknown fields, missing
fields, invalid zone expressions, unknown route zones, and unknown target names
fail validation.

See [Routing Engine](Routing-Engine).

## Runtime Control

`control` is optional. `control: null`, omitted `control`, omitted `control.unix`, or `control.unix.enabled: false` leaves runtime control disabled.

When `control.unix` is present, `enabled` is required and must be a boolean.

```yaml
control:
  unix:
    enabled: true
    socket_path: /run/aismixer/control.sock
    socket_mode: "0660"
    max_request_bytes: 1048576
```

Unknown fields are rejected. `socket_path` is required when enabled.
`socket_mode` must be a quoted, canonical four-character octal string from
`"0000"` to `"0777"`, such as `"0660"`; unquoted numbers and other spellings are
rejected because YAML would lose the intended radix. When omitted it defaults
to `"0660"`. `max_request_bytes` must be a positive integer and defaults to
1,048,576.

See [Runtime Routing Control](Runtime-Routing-Control).

## Keys

`aismixer` server keys are installed under:

```text
/etc/aismixer/keys/aismixer_private.pem
/etc/aismixer/keys/aismixer_public.pem
```

Authorized station public keys are normally stored in:

```text
/etc/aismixer/authorized_keys.yaml
```

Station private keys belong on `nmea_sproxy` stations, not on the `aismixer` host.

Standard installed station paths are:

```text
/etc/nmea_sproxy/keys/station_private.pem
/etc/nmea_sproxy/keys/station_public.pem
/etc/nmea_sproxy/keys/aismixer_public.pem
```

`station_private.pem` is the station's long-term P-256 identity key.
`aismixer_public.pem` is the station's out-of-band trust anchor for the
`aismixer` identity. The corresponding station public-key value is authorized
on `aismixer` under the same name as the proxy `station_id`:

```yaml
authorized_clients:
  - name: boat_001
    pubkey: <compressed-public-key-base64>
```

The authorized value must be canonical standard base64 for a valid 33-byte
compressed P-256 point; malformed or non-canonical values fail startup.

Long-term identity keys authenticate the exchange and do not participate in
ECDHE shared-secret derivation. Valid existing PEM files, canonical compressed
station public-key values, and trust configuration remain usable when both
endpoints move to a newer release line; only the wire protocol changes.

## UDPSEC Endpoint Compatibility

Run the `aismixer` secure listener and its `nmea_sproxy` stations from the same
release line. v0.3.0 and the OpenWrt `0.3.0-r1` packages implement UDPSECv2
with session continuity and do not interoperate with v0.2.1 or the OpenWrt
`0.2.1-r4` packages, so upgrade and roll back both ends together; v0.2.0 and
later releases do not interoperate with v0.1.0. There is no compatibility
mode, negotiation switch, or automatic downgrade, and no protocol-selection
setting. Identity-key and trusted-key settings carry over unchanged between
these lines, but check UDPSEC ports after every upgrade or rollback: v0.3.0
seeds use 17779, earlier seeds used 19999 on the mixer and 17777 on stations,
OpenWrt may replace a never-edited configuration file with the incoming
default, and a legacy top-level station configuration without `output:` or
`remote_port` follows the built-in default, 19999 in v0.2.1 and 17779 in
v0.3.0. A nonzero `session_refresh_interval` now runs an in-session key-epoch
refresh instead of a fresh handshake. See
[Release and Compatibility](Release-and-Compatibility).

See also the retained [Configuration Reference](Configuration-Reference) URL and [Operational Boundaries](Known-Limitations).
