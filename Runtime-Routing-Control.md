# Runtime Routing Control

The opt-in local Unix-domain control plane supports routing inspection and
mutation plus read-only process-local runtime statistics. It is not a remote
monitoring service, and it does not persist either routing changes or metrics.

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

The transport is a POSIX Unix-domain socket using newline-delimited JSON
frames. The control protocol is versioned. Current protocol version is `2`
(v0.2.1 used `1`); it is unrelated to the UDPSEC protocol version. There is no
negotiation or fallback: `aismixer` answers any other version with
`unsupported_version`, and a mismatched `aismixerctl` fails every command with
`Unsupported routing control response version.` Use the `aismixerctl` from the
same release as the running `aismixer`, and restart `aismixer` after an upgrade
or rollback (OpenWrt package hooks do not guarantee that restart).

Supported methods:

| Method | Purpose |
|---|---|
| `routing.status` | Return generation, enabled flag, zone names, route names, and configured string target names. |
| `routing.replace` | Compile, validate, and atomically install a candidate routing section. |
| `routing.disable` | Atomically install a disabled routing snapshot and return to legacy broadcast mode. |
| `runtime.statistics` | Return aggregate queue, processor, and egress-operation statistics. |
| `runtime.statistics.inputs` | Return detailed input traffic, optionally filtered by exact input name. |
| `runtime.statistics.outputs` | Return detailed per-target output traffic, optionally filtered by exact numeric target ID or external name. |

Every request carries a `request_id`. Responses return the same ID.

### Read-only statistics methods

Protocol method names and CLI command spelling are separate interfaces:

- `runtime.statistics` accepts no `params`. Its result contains
  `ingress_queues`, `processing_queue`, `processor`, `egress_queue`, and
  `egress_operations`.
- `runtime.statistics.inputs` accepts absent or empty parameters, or exactly
  `{ "input": <non-empty string> }`. Filtering uses exact input-name equality;
  no match returns an empty `inputs` list.
- `runtime.statistics.outputs` accepts absent or empty parameters, or exactly
  one of non-negative integer `target_id` and non-empty string `name`.
  Filtering uses exact equality; no match returns an empty `outputs` list.

These methods only read the runtime statistics provider. They do not replace,
disable, reset, or otherwise mutate routing or processing state. Conversely,
routing status, replacement, and disable do not implicitly pull or reset
statistics. See [Runtime Observability](Runtime-Observability) for field
meaning and scope.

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

Each valid ingress item first becomes an `IngressFrame`, either directly or
through the legacy `IngressEvent` adapter. A fan-in reader then waits for a
shared processing-capacity permit. Only after capacity is available does it
read one routing snapshot, call `match_target_ids(frame.source_id)` when the
table is active, construct the immutable target-only `ProcessingSnapshot`, and
bind frame plus snapshot into one `ProcessingWorkItem`.

The processor receives no routing table and performs no string-name lookup.
All sentences from the bound frame keep the same target tuple. A frame still
waiting for processing capacity has no snapshot and can therefore observe a
successful replacement or disable at eventual admission. An already admitted
work item retains its bound routing generation and numeric target IDs. Invalid
compatibility events and unsupported queue items acquire no snapshot or
routing match.

See the canonical
[behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md)
for the exact snapshot boundary.

## Process And Persistence Scope

Runtime routing state is process-local and non-persistent. It is not written back to `config.yaml`, does not survive restart, and does not synchronize across multiple `aismixer` processes.

Runtime routing updates do not dynamically create or remove ingress or egress
adapters. Replacement is validated against external target names already
available in the running process. The compiled dense numeric IDs are
process-local and are not configuration, protocol, or stable status
identifiers.

## `aismixerctl`

The conventional-Linux installer places the wrapper at
`/usr/local/bin/aismixerctl`; the OpenWrt package installs it as
`/usr/bin/aismixerctl`. Both use `/run/aismixer/control.sock` as the default
socket.

### One-shot mode

One-shot commands are suitable for scripts and JSON-oriented operation. A
successful command prints the validated JSON response envelope.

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

```bash
aismixerctl show statistics
aismixerctl show statistics inputs
aismixerctl show statistics inputs udp-ingress:0:station-a
aismixerctl show statistics outputs
aismixerctl show statistics outputs 1
aismixerctl show statistics outputs udp:aishub
```

Use `--socket` to override the default:

```bash
aismixerctl --socket /custom/control.sock status
```

`replace --file` accepts either a full config containing top-level `routing:` or a direct routing section containing only `zones:` and `routes:`. `routing: null` is not a replacement request; use `disable`.

Run an unfiltered view first to discover filter values. An input filter matches
the exact `SELECTOR` column: `<kind>-ingress:<index>` for an input without an
`id`, or `<kind>-ingress:<index>:<id>` for a named one, such as
`udp-ingress:0:station-a`. Selectors are address-independent; the `INPUT`
column is a human-readable label and is never matched. In v0.2.1 an input
without an `id` had an address-bearing selector such as
`udp-ingress:0:0.0.0.0:17778`; such a filter now returns an empty list rather
than an error. For an output filter,
decimal digits select the exact numeric `target_id`; any other non-empty value
selects the exact external target name.

### Interactive mode

Running `aismixerctl` with no command opens the operator shell:

```text
$ sudo aismixerctl
aismixerctl> status
aismixerctl> show statistics
aismixerctl> show statistics inputs
aismixerctl> show statistics outputs
aismixerctl> exit
```

The interactive commands are:

```text
status
replace --file FILE [--expected-generation N]
disable [--expected-generation N]
show statistics
show statistics inputs [SELECTOR]
show statistics outputs [OUTPUT]
help
exit
quit
```

The shell uses shell-style quoting and parsing. When a compatible line editor
is available, it provides line editing, basic completion, and best-effort
history under `$XDG_STATE_HOME/aismixer/aismixerctl_history`, falling back to
`~/.local/state/aismixer/aismixerctl_history`. EOF exits cleanly. Ctrl+C while
editing or executing returns to the prompt. Interactive and one-shot commands
share the same request builder and dispatcher; successful statistics are
rendered as tables in the shell rather than as raw JSON.

## Runtime Directory And Authorization

The repository-managed `aismixer.service` includes:

```text
RuntimeDirectory=aismixer
RuntimeDirectoryMode=0755
```

When the installed systemd service starts, systemd creates `/run/aismixer`
before the `aismixer` process starts. systemd removes that runtime directory
after the service stops. `/run/aismixer` is temporary runtime state, not
persistent configuration.

On OpenWrt, `/etc/init.d/aismixer` prepares `/run/aismixer` before registering
the service with procd, and the packaged configuration enables the control
socket by default. See [OpenWrt Deployment](OpenWrt-Deployment).

If `aismixer` is run outside that systemd unit, provide an equivalent parent
directory for the configured socket path.

Filesystem ownership, group, and mode are the current authorization boundary.
There is no application-level control token. A dedicated `aismixer` service
user/group and explicit control-socket group policy have not yet been
introduced.

The control protocol does not rewrite configuration files, persist a rollback
history or statistics, reset counters, or synchronize another `aismixer`
process. Its statistics are process-local observations, not remote monitoring
or delivery acknowledgement.

See [Architecture Overview](Architecture),
[Runtime Observability](Runtime-Observability),
[Routing Engine](Routing-Engine),
[State, Lifecycle, and Limits](State-Lifecycle-and-Limits), and
[Operational Boundaries](Known-Limitations).
