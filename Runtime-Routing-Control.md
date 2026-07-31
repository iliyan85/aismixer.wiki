# Runtime Routing Control

Runtime routing control is an opt-in local Unix-domain control plane for inspecting, replacing, or disabling the active process-local routing snapshot.

It is disabled unless explicitly enabled:

```yaml
control:
  unix:
    enabled: true
    socket_path: /run/aismixer/control.sock
    socket_mode: "0660"
    max_request_bytes: 1048576
```

Adding `control:` or `control.unix:` without `enabled: true` does not enable the server.

## Protocol

The transport is a POSIX Unix-domain socket using newline-delimited JSON frames. The routing-control protocol is versioned. Current protocol version is `1`.

Supported methods:

| Method | Purpose |
|---|---|
| `routing.status` | Return generation, enabled flag, zone names, route names, and configured string target names. |
| `routing.replace` | Compile, validate, and atomically install a candidate routing section. |
| `routing.disable` | Atomically install a disabled routing snapshot and return to legacy broadcast mode. |

Every request carries a `request_id`. Responses return the same ID.

## Replacement Semantics

`routing.replace` validates the full candidate routing section and resolves all
operator-facing target-name strings against the current `Forwarder` registry.
It compiles the complete immutable numeric target-only routing plan before
changing runtime state. Parse, validation, unknown-target, or compilation
failure leaves the active snapshot and generation unchanged.

Successful `routing.replace` installs only the fully compiled candidate.
Successful `routing.replace` and `routing.disable` operations replace the
immutable routing snapshot and increment the process-local generation.

`expected_generation` is optional optimistic concurrency control. If the running generation differs, the server rejects the update with `stale_generation` and returns both expected and actual generation values.

The CLI does not automatically retry stale updates. Operators should fetch fresh status and intentionally retry with the current generation.

Each valid queue item first reaches the accepted `IngressFrame` boundary,
either directly or through the legacy `IngressEvent` adapter. The processor
stage captures one routing snapshot per accepted frame and, only when its
table is active, calls `match_target_ids(frame.source_id)` once. It then builds
an immutable target-only `ProcessingSnapshot` from the routing generation,
deduplication mode, and ordered numeric target IDs. The processor receives no
routing table and performs no string-name lookup. All sentences from that
frame keep the same target tuple. A successful replacement or disable
operation affects the next accepted frame, while invalid compatibility events
and unsupported queue items acquire no snapshot or routing match.

See the [Behavioural Contract](Behavioural-Contract) for the exact snapshot boundary.

## Process And Persistence Scope

Runtime routing state is process-local and non-persistent. It is not written back to `config.yaml`, does not survive restart, and does not synchronize across multiple AISMixer processes.

Runtime routing updates do not dynamically create or remove ingress or egress
adapters. Replacement is validated against external target names already
available in the running process. The compiled dense numeric IDs are
process-local and are not configuration, protocol, or stable status
identifiers.

## Installed CLI

The installed wrapper is `/usr/local/bin/aismixerctl`. Its default socket is `/run/aismixer/control.sock`.

```bash
aismixerctl status
```

```bash
aismixerctl replace \
  --file /path/to/routing-update.yaml
```

```bash
aismixerctl disable
```

Use `--socket` to override the default:

```bash
aismixerctl --socket /custom/control.sock status
```

`replace --file` accepts either a full config containing top-level `routing:` or a direct routing section containing only `zones:` and `routes:`. `routing: null` is not a replacement request; use `disable`.

## Runtime Directory And Authorization

The repository-managed `aismixer.service` includes:

```text
RuntimeDirectory=aismixer
RuntimeDirectoryMode=0755
```

When the installed systemd service starts, systemd creates `/run/aismixer` before AISMixer starts. systemd removes that runtime directory after the service stops. `/run/aismixer` is temporary runtime state, not persistent configuration.

If AISMixer is run outside that systemd unit, provide an equivalent parent directory for the configured socket path.

Filesystem ownership, group, and mode are the current authorization boundary. There is no application-level control token. A dedicated AISMixer service user/group and explicit control-socket group policy have not yet been introduced.

The control protocol does not rewrite configuration files, persist a rollback history, export state statistics, or synchronize another AISMixer process.

See [Architecture Overview](Architecture), [State, Lifecycle, and Limits](State-Lifecycle-and-Limits), and [Operational Boundaries](Known-Limitations).
