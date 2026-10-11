# Installation and Operations

This page covers the repository-managed deployment on Debian-family hosts with
systemd, such as Debian, Ubuntu, and Raspberry Pi OS. The installers check
their dependencies as Debian packages. OpenWrt uses signed APK packages and
procd instead; see [OpenWrt Deployment](OpenWrt-Deployment). A Raspberry Pi is
one deployment platform among others, typically as a station next to a
receiver; nothing in AISMixer is specific to it.

> **Which version you install.** v0.3.0, the latest tagged release, includes
> UDPSECv2 session continuity, and the OpenWrt `0.3.0-r1` packages are built
> from the same source. A fresh `git clone` installs current `main`, which can
> move ahead of the release; run `git checkout v0.3.0` before the installer to
> install exactly the release. v0.3.0 does not interoperate over UDPSEC with
> v0.2.1 or OpenWrt `0.2.1-r4` endpoints: install from the `v0.2.1` tag
> (`git checkout v0.2.1`) only to keep or roll back a whole relation on that
> line. Either way, run the mixer and its UDPSEC stations on the same release
> line; see [Release and Compatibility](Release-and-Compatibility).

Systematic verification of the installers, services, UDPSEC, and control
socket on Linux and Raspberry Pi hosts is still listed as remaining
deployment-hardening work on the [Roadmap](Roadmap).

## `aismixer` on Debian-family hosts

### Install

```bash
sudo apt install python3-setproctitle python3-yaml python3-cryptography
git clone https://github.com/iliyan85/aismixer
cd aismixer
./install.sh
```

The lifecycle scripts run directly as root, use `sudo` for another user, and
stop with an explanation if neither is possible. `install.sh`:

- checks the three Debian packages and prints the `apt install` command for a
  missing one;
- installs the Python runtime, `core/`, and `tools/` under `/opt/aismixer`;
- seeds `/etc/aismixer/config.yaml` and `udp_alias_map.yaml` only when absent,
  creates `/etc/aismixer/keys` with mode `0700`, and creates an empty
  `authorized_keys.yaml` only when absent;
- installs `/etc/systemd/system/aismixer.service` and
  `/usr/local/bin/aismixerctl`; and
- reloads systemd and enables the service at boot **without starting it**.

### Layout

| Path | Contents | Install and update |
| --- | --- | --- |
| `/opt/aismixer` | Runtime code and the key tool | Replaced by `update.sh` |
| `/etc/aismixer/config.yaml` | Operator configuration | Seeded once, then preserved |
| `/etc/aismixer/udp_alias_map.yaml` | Optional plain-UDP alias map | Seeded once, then preserved |
| `/etc/aismixer/authorized_keys.yaml` | Authorized UDPSEC stations | Created empty once, then preserved |
| `/etc/aismixer/keys/` | Mixer UDPSEC identity | Preserved; never shipped |
| `/run/aismixer/` | Runtime directory for the control socket | Created by systemd while the service runs, removed after stop |
| `/usr/local/bin/aismixerctl` | Operator CLI wrapper | Replaced by `update.sh` |

### The systemd unit

The repository unit runs `/usr/bin/python3 -u /opt/aismixer/aismixer.py` with
`Restart=always`, `RuntimeDirectory=aismixer`, and
`RuntimeDirectoryMode=0755`. Unbuffered output lets the sparse `Runtime:`
status lines reach the journal promptly.

The unit sets no `User=` or `Group=`, so the service runs as root. Operators who
want privilege separation must create a dedicated account and add matching
directives themselves. With the default root-owned socket and mode `"0660"`,
local control is effectively root-only until such a policy is defined.

### Before the first start

The seeded configuration has broad listeners (UDPSEC on port 17779, plain UDP on
17778 for IPv4 and 17770 for IPv6) without application allow-lists, and two
example forwarders on `127.0.0.1`. Before starting, set listen addresses and
ports, `allow_from`, forwarders, routing, host firewall rules, and UDPSEC
authorization for the deployment. A minimal example is in
[Quick Start](Quick-Start#2-write-a-minimal-configuration). The v0.3.0 seed and
this Wiki's UDPSEC examples use port 17779; a configuration seeded before
v0.3.0 keeps 19999, because updates preserve it. Whichever port the mixer
listens on, every station's `output.port` must match it.

```bash
sudoedit /etc/aismixer/config.yaml
sudoedit /etc/aismixer/authorized_keys.yaml
sudo systemctl start aismixer
sudo systemctl status aismixer
sudo journalctl -u aismixer -f
```

**Server identity.** The mixer prepares its UDPSEC identity only when
`sec_inputs` configures secure ingress; a plain-UDP-only configuration creates
no keys. When secure ingress is active, an entirely absent key pair is
generated, a valid pair is kept, and partial, invalid, or mismatched material
stops startup without being replaced. If the private key is the intended
identity, the public half can be repaired explicitly:

```bash
sudo python3 /opt/aismixer/tools/aismixer_keys.py server --repair-public
```

Restart `aismixer` after editing `authorized_keys.yaml`; it is read at startup.

### Update

```bash
git pull --ff-only
./update.sh
systemctl status aismixer
```

`update.sh` refreshes `/opt/aismixer`, the unit, and the CLI wrapper, reloads
systemd, and runs `systemctl restart aismixer`. The restart also starts a
service that was intentionally stopped. Configuration and keys under
`/etc/aismixer` are not modified; on a host first installed before v0.3.0,
check `/etc/aismixer/udp_alias_map.yaml` for developer lab aliases you did not
add (v0.3.0 seeds an empty map). Update UDPSEC stations in the same
maintenance window (see [Coordinated UDPSEC updates](#coordinated-udpsec-updates)).

On a checkout of a release tag, such as after `git checkout v0.3.0`,
`git pull --ff-only` fails because no branch is checked out. Run
`git fetch --tags` and check out the new tag instead, then run the updater; use
the same tag on the mixer and its stations.

### Uninstall

`./uninstall.sh` stops and disables the service and removes `/opt/aismixer`,
the unit, and the CLI wrapper, keeping `/etc/aismixer`.
`./uninstall.sh --purge-config` additionally deletes `/etc/aismixer`, including
configuration and key material. Use it only when that is intended.

### Local control

Local control is disabled until `control.unix.enabled: true` is configured (see
[Configuration](Configuration#runtime-control)). The default client socket is
`/run/aismixer/control.sock`:

```bash
sudo aismixerctl status
sudo aismixerctl show statistics
```

See [Runtime Routing Control](Runtime-Routing-Control) and
[Runtime Observability](Runtime-Observability).

## `nmea_sproxy` on Debian-family hosts

### Install

```bash
sudo apt install python3-setproctitle python3-yaml python3-cryptography python3-serial
git clone https://github.com/iliyan85/aismixer
cd aismixer
./nmea_sproxy/install.sh
```

`nmea_sproxy/install.sh`:

- installs the proxy, its input and output adapters, the shared `core`
  modules it needs, and the key tool under `/opt/nmea_sproxy`;
- seeds `/etc/nmea_sproxy/config.yaml` only when absent and creates
  `/etc/nmea_sproxy/instances/` and `/etc/nmea_sproxy/keys/` (mode `0700`);
- installs `nmea_sproxy.service` and `nmea_sproxy@.service`; and
- enables only the singleton unit and starts nothing.

It neither creates a station identity nor provisions trust. Complete
[identity and trust](Secure-UDP-and-nmea-sproxy#identity-and-trust) before
starting a UDPSEC relation.

### Units

| Unit | Configuration | Notes |
| --- | --- | --- |
| `nmea_sproxy.service` | `/etc/nmea_sproxy/config.yaml` | Enabled by the installer; not started |
| `nmea_sproxy@<name>.service` | `/etc/nmea_sproxy/instances/<name>.yaml` | One unit per additional relation |

Both run `/opt/nmea_sproxy/nmea_sproxy.py` as root with `Restart=always` and a
five-second `RestartSec`, and set the process title to `nmea_sproxy` or
`nmea_sproxy@<name>`. Do not start an incomplete UDPSEC configuration: a
persistent configuration or trust error becomes a restart loop. Stop the unit
before repairing it.

### Several relations on one host

```bash
sudo cp /etc/nmea_sproxy/config.yaml /etc/nmea_sproxy/instances/boat.yaml
sudoedit /etc/nmea_sproxy/instances/boat.yaml
sudo systemctl enable --now nmea_sproxy@boat.service
sudo systemctl status nmea_sproxy@boat.service
sudo journalctl -u nmea_sproxy@boat.service -f
```

- Instance names are free operator labels: `nmea_sproxy@yacht.service` and
  `nmea_sproxy@balchik_roof.service` are as valid as `nmea_sproxy@boat.service`.
- Each instance needs its own UDP listener or serial device. systemd does not
  detect collisions in advance; a conflict appears as a runtime failure.
- For a named-only deployment, run
  `sudo systemctl disable --now nmea_sproxy.service`.

### Serial devices

| Connection | Typical device |
| --- | --- |
| USB-UART adapter (FTDI, CP210x, CH34x) | `/dev/ttyUSB*` |
| USB CDC ACM receiver | `/dev/ttyACM*` |
| Native UART | `/dev/ttyS*` or another platform-specific TTY |
| Persistent alias (udev on full distributions) | `/dev/serial/by-id/...` |

- Prefer `/dev/serial/by-id/...`; `ttyUSB0`/`ttyACM0` numbering can change with
  boot order or when another device is attached.
- The services run as root. A manual run as another user needs permission on
  the device, normally through the group that owns it (commonly `dialout`).
- Attach each receiver to exactly one relation.
- Confirm what the kernel created with `ls -l /dev/serial/by-id/ /dev/ttyUSB* /dev/ttyACM*`
  and `dmesg | tail`. A bounded raw read with pySerial is shown in
  [OpenWrt Deployment](OpenWrt-Deployment#optional-raw-serial-verification); it
  works the same way on Debian.

### Update and uninstall

```bash
git pull --ff-only
./nmea_sproxy/update.sh
sudo systemctl restart nmea_sproxy.service
```

`update.sh` refreshes the runtime, key helper, and unit files and reloads
systemd. It does not change `/etc/nmea_sproxy`, and it neither restarts nor
starts any relation: restart every relation that should run (the singleton,
each named instance, and any manually started process) yourself.
`systemctl restart` also starts a stopped unit, so in a named-only deployment
restart only the named instances, not `nmea_sproxy.service`. On a tag
checkout, replace `git pull --ff-only` as described for the mixer above.

`./nmea_sproxy/uninstall.sh` stops and disables the proxy units and removes the
runtime and unit files, keeping `/etc/nmea_sproxy`. With `--purge-config` it
also deletes every configuration and key there.

## Coordinated UDPSEC updates

UDPSEC endpoints on different release lines cannot talk to each other, and there
is no compatibility mode. A practical sequence:

1. Plan one maintenance window for the mixer and all of its stations.
2. Update the mixer with `./update.sh`; it restarts the service.
3. Update every station with `./nmea_sproxy/update.sh` and restart each
   relation that should run. Upgrade OpenWrt devices as described in
   [OpenWrt Deployment](OpenWrt-Deployment#updates-rollback-and-removal): one
   `apk` command per device that names only its installed AISMixer packages,
   then restart each service that should run and stop each one that should
   stay stopped.
4. Check that every station's UDPSEC destination port (`output.port`, legacy
   `remote_port`, or the built-in default, 17779 since v0.3.0) equals the
   mixer's `sec_inputs` `listen_port`; a mixer configuration kept from v0.2.1
   may still listen on `19999`.
5. Confirm `Mutual ECDHE session confirmed.` on every station and
   `[+] Confirmed secure session for <station> @ <address>` on the mixer. A
   mixed-version pair instead logs
   `Handshake error ... invalid ClientHello packet format` on the mixer and
   `No response from server during handshake.` on the station, even with
   matching ports.

The Debian updaters keep identity keys, trusted public keys, authorization
files, and configuration; on OpenWrt, a never-edited configuration file may be
replaced by the incoming default. To roll back, roll back the mixer and its
stations together. Plain UDP is a separately configured trusted-network mode,
not a recovery path.

## Operational boundaries

- Neither installer creates durable processing state. A restart discards
  runtime routing changes, UDPSEC sessions, and all runtime counters.
- Local control is opt-in, POSIX-only, and authorized by file permissions.
- Deduplication, assembly, queue, and UDPSEC capacities are code defaults, not
  YAML settings.

See [Operational Boundaries](Known-Limitations), [Troubleshooting](Troubleshooting),
and the retained [Operations and Deployment](Operations-and-Deployment) URL.
