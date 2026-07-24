# Configuration

AISMixer loads `/etc/aismixer/config.yaml` when it exists. Otherwise it loads `config.yaml` in the current working directory.

The examples in the main repository are inactive until copied or adapted by an operator:

- [Examples guide](https://github.com/iliyan85/aismixer/blob/main/examples/README.md)
- [config-routing.yaml](https://github.com/iliyan85/aismixer/blob/main/examples/config-routing.yaml)
- [config-routing-control.yaml](https://github.com/iliyan85/aismixer/blob/main/examples/config-routing-control.yaml)
- [routing-update.yaml](https://github.com/iliyan85/aismixer/blob/main/examples/routing-update.yaml)

## Top-Level Options

| Key | Purpose |
|---|---|
| `station_id` | Preferred emitted TAG `s` label when non-empty. Separate from routing `source_id`. |
| `debug` | Enables debug printing. |
| `udp_inputs` | Direct plain UDP listeners. |
| `sec_inputs` | Direct UDPSEC listeners. |
| `forwarders` | UDP output destinations. |
| `udp_alias_map_file` | Optional UDP remote-IP to alias map. |
| `g_preserve_ingress_gid` | Preserve valid ingress TAG `g` group ID when possible. |
| `g_id_digits` | Digit count for generated numeric TAG `g` IDs. |
| `g_always_tag_single` | Emit TAG `g` on single-sentence output when true. |
| `c_preserve_ingress_c` | Controls ingress TAG `c` preservation; single-sentence and multipart semantics differ. |
| `routing` | Optional static routing table. |
| `control` | Optional runtime control configuration. |

## Limits that are not YAML settings

The Python reference state objects support constructor arguments named `max_entries`, `max_fragments_per_group`, and `max_pending_groups`. The current service constructs those objects with their `None` defaults and exposes no YAML keys for them.

UDPSEC replay, session, and per-session nonce capacities are hard production defaults in `SecureState`; they are also not operator YAML tuning keys.

See [State, Lifecycle, and Limits](State-Lifecycle-and-Limits) before embedding these objects programmatically.

## TAG c Preservation

Valid ingress TAG `c` values are non-empty and digit-only. When `c_preserve_ingress_c` is enabled, a valid non-zero value may be preserved for a single-sentence AIS message; single-sentence `c:0` retains the server-time compatibility fallback.

For a multipart group, AISMixer selects the numerically minimum valid TAG `c` observed during the live assembler generation, independently of arrival order and completion ordinal. Multipart `c:0` is preserved as `0`. When preservation is disabled or no valid value is available, output uses server time. The single/multipart `c:0` difference is intentional compatibility behavior.

See [TAG Handling](TAG-Handling) and the [Behavioural Contract](Behavioural-Contract) for the exact rules.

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
    listen_port: 29999
    allow_from:
      - 2001:db8:42::/64
```

UDPSEC routing identity comes from the authenticated station ID, not from `sec_inputs[].id`.

## Forwarders

```yaml
forwarders:
  - id: aishub
    host: 192.0.2.20
    port: 10110
    source_ip: 192.0.2.15
```

Named forwarders create target IDs such as `udp:aishub`. Unnamed forwarders are valid only in legacy broadcast mode.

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

`routing` must contain only `zones` and `routes`. Unknown fields, missing fields, invalid zone expressions, unknown route zones, and unknown target IDs fail validation.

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

Unknown fields are rejected. `socket_path` is required when enabled. `socket_mode` accepts octal integer or string forms such as `0o660`, `"660"`, or `"0660"`. `max_request_bytes` must be a positive integer.

See [Runtime Routing Control](Runtime-Routing-Control).

## Keys

AISMixer server keys are installed under:

```text
/etc/aismixer/keys/aismixer_private.pem
/etc/aismixer/keys/aismixer_public.pem
```

Authorized station public keys are normally stored in:

```text
/etc/aismixer/authorized_keys.yaml
```

Station private keys belong on `nmea_sproxy` stations, not on AISMixer.

See also the retained [Configuration Reference](Configuration-Reference) URL and [Operational Boundaries](Known-Limitations).
