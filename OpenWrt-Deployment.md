# OpenWrt Deployment

OpenWrt 25.12 is a full edge-deployment target. A router can run
`nmea_sproxy` next to an AIS receiver, run `aismixer` as a local mixer, or both.
The signed AISMixer packages run the Python implementation as procd services.
This page covers feed selection, storage, safe installation, service
lifecycle, UDPSEC trust provisioning, serial receivers, and updates.

> **Package line and compatibility.** The published packages are
> **`0.2.1-r4`**, built from the pinned **v0.2.1** release source. They predate
> the UDPSECv2 session continuity in current `main` (session locator, key-epoch
> refresh, path migration, and liveness recovery), and their UDPSEC wire format
> does **not** interoperate with current source builds. Do not pair a packaged
> station with a mixer installed from current `main`, or the reverse. Keep both
> ends of every UDPSEC relation on the same release line. Packages containing
> the newer work need a later release, at which the package recipe is repinned
> and the feeds are rebuilt. See [Release and Compatibility](Release-and-Compatibility).

## Supported scope

| Item | Current published support |
| --- | --- |
| OpenWrt version | 25.12 |
| Feeds | `x86_64`, `mips_24kc` |
| Package version | `0.2.1-r4` for `aismixer-common`, `aismixer`, and `nmea_sproxy` |
| Source | Pinned v0.2.1 release commit |
| Runtime | Python 3 |
| Service manager | procd, through `/etc/init.d/aismixer` and `/etc/init.d/nmea_sproxy` |
| Repository | Signed APK v3 repository at `aismixer.net` |
| Configuration | YAML files under `/etc/aismixer` and `/etc/nmea_sproxy`; no UCI integration |

| Feed | Signed repository index |
| --- | --- |
| `x86_64` | [`https://aismixer.net/openwrt/25.12/x86_64/packages.adb`](https://aismixer.net/openwrt/25.12/x86_64/packages.adb) |
| `mips_24kc` | [`https://aismixer.net/openwrt/25.12/mips_24kc/packages.adb`](https://aismixer.net/openwrt/25.12/mips_24kc/packages.adb) |

## Package architecture versus feed architecture

The packages declare `PKGARCH:=all` because their Python and shell payload is
architecture-independent. That does not make them available in every feed: they
depend on target-specific Python, cryptography, serial, and YAML packages from
the official OpenWrt feeds. `x86_64` and `mips_24kc` are the feeds currently
built, published, and validated; other targets are not intentionally excluded,
but no other feed is published.

Select the AISMixer feed that matches the architecture of the **official
OpenWrt feeds** configured on the device. Tools such as `apk --print-arch` may
report a broad value (for example `mips`) rather than the feed architecture
(`mips_24kc`). Inspect the configured feeds instead:

```sh
grep '/packages/' /etc/apk/repositories.d/distfeeds.list
# or
cat /etc/apk/repositories.d/distfeeds.list
```

`/etc/apk/repositories.d/distfeeds.list` is the OpenWrt 25.12 layout; later
OpenWrt releases may organize repository configuration differently.

## Plan writable storage

Python, its cryptography and serial libraries, and the AISMixer packages need
materially more writable space than a minimal OpenWrt image. Check before
installing:

```sh
df -h /
```

Packages install into the active overlay. If internal writable storage is
insufficient, extroot is the standard OpenWrt way to place the overlay on
external storage. It is not mandatory when space suffices. When services depend
on external storage, use storage that is stable and present at boot.

## Package model

| Package | Contents | Depends on |
| --- | --- | --- |
| `aismixer-common` | Shared Python modules under `/usr/lib/aismixer/core/` and the key tool `/usr/lib/aismixer/tools/aismixer_keys.py` | Python 3, cryptography |
| `aismixer` | Mixer, router, UDPSEC server, `/usr/bin/aismixer`, `/usr/bin/aismixerctl`, `/etc/init.d/aismixer` | `aismixer-common` of exactly the same version and revision |
| `nmea_sproxy` | Station proxy `/usr/bin/nmea_sproxy`, `/etc/init.d/nmea_sproxy` | `aismixer-common` of exactly the same version and revision, pySerial |

`aismixer` and `nmea_sproxy` install independently; APK resolves
`aismixer-common` automatically. The exact-revision pin keeps the shared runtime
modules in lockstep with the service that imports them.

Configuration and identity layout:

| Path | Package treatment |
| --- | --- |
| `/etc/aismixer/config.yaml` | Declared conffile |
| `/etc/aismixer/udp_alias_map.yaml` | Declared conffile |
| `/etc/aismixer/authorized_keys.yaml` | Declared conffile (ships `authorized_clients: []`) |
| `/etc/aismixer/keys/` | Empty directory, mode `0700`; identity generated locally |
| `/etc/nmea_sproxy/config.yaml` | Declared conffile (the singleton relation) |
| `/etc/nmea_sproxy/instances/` | Shipped empty; operator-created named relations, not conffiles |
| `/etc/nmea_sproxy/keys/` | Empty directory, mode `0700`; identity and trust provisioned locally |

No private key is shipped in any package.

## Trust the repository and add the feed

Repository trust material:

- public key: [`https://aismixer.net/openwrt/keys/aismixer-openwrt.pem`](https://aismixer.net/openwrt/keys/aismixer-openwrt.pem)
- SHA-256 of the key file:
  `170d30219e0e05d59898cd8ccd5ec9804e915df7882ab56b8e869ef6e99c8f9c`

Both feeds are signed with this key. As `root`, after choosing the architecture
as described above:

```sh
AISMIXER_ARCH='x86_64'
# or:
# AISMIXER_ARCH='mips_24kc'

wget -O /etc/apk/keys/aismixer-openwrt.pem \
  https://aismixer.net/openwrt/keys/aismixer-openwrt.pem
chmod 0644 /etc/apk/keys/aismixer-openwrt.pem
sha256sum /etc/apk/keys/aismixer-openwrt.pem

REPO_FILE=/etc/apk/repositories.d/customfeeds.list
REPO_URL="https://aismixer.net/openwrt/25.12/${AISMIXER_ARCH}/packages.adb"

grep -qxF "$REPO_URL" "$REPO_FILE" 2>/dev/null || {
  printf '\n# AISMixer OpenWrt 25.12 %s repository\n%s\n' \
    "$AISMIXER_ARCH" "$REPO_URL" >> "$REPO_FILE"
}

apk update
```

This adds the feed without replacing other custom repositories. Once the key
is trusted, APK signatures authenticate the repository and packages. Checking
the fingerprint from the same HTTPS origin is a useful integrity check, not an
independent second trust channel. Never use `--allow-untrusted`, and do not run
a blanket `apk upgrade` as part of an AISMixer installation.

## Install `aismixer`

**First-start safety.** OpenWrt package hooks enable **and start** the service
during `apk add`, before you have reviewed anything. The packaged configuration
listens broadly: UDPSEC on port 19999, plain UDP on 17778 (IPv4) and 17770
(IPv6) without allow-lists, with local control enabled. Apply firewall rules or
network isolation **before** installing, then stop the service immediately and
configure it:

```sh
apk add aismixer
/etc/init.d/aismixer stop
vi /etc/aismixer/config.yaml
vi /etc/aismixer/authorized_keys.yaml
/etc/init.d/aismixer start
/etc/init.d/aismixer status
logread -e aismixer
```

Before each start, the init script:

1. creates `/etc/aismixer/keys` (mode `0700`) and `/run/aismixer`;
2. if the server private key exists, derives or repairs the matching public key;
3. if only a public key exists, refuses to start rather than replace the
   identity (`Refusing to replace incomplete server identity: public key exists without private key`);
4. if neither exists, generates a new local server identity; and
5. registers the process with procd, with logging to logd and a respawn
   policy.

This differs from Debian-family deployments, where the server identity is
prepared only when `sec_inputs` is configured. The packaged configuration
enables the control socket at `/run/aismixer/control.sock`; the CLI is
`/usr/bin/aismixerctl` (see [Runtime Routing Control](Runtime-Routing-Control)).

## Install `nmea_sproxy`

Install the station proxy instead of, or alongside, the mixer:

```sh
apk add nmea_sproxy
/etc/init.d/nmea_sproxy stop
vi /etc/nmea_sproxy/config.yaml
# provision /etc/nmea_sproxy/keys as described below
/etc/init.d/nmea_sproxy start
/etc/init.d/nmea_sproxy status
logread -e nmea_sproxy
```

The seeded relation reads UDP on `::` port 50000 without `allow_from` and sends
UDPSEC to the placeholder `192.0.2.10` port `17777`, while the packaged mixer
configuration listens on 19999, a known mismatch in the shipped files to be
corrected separately. This Wiki's examples use 17779 for UDPSEC. Ports are
operator-chosen: make the mixer's `sec_inputs` port and every station's
`output.port` agree, set `output.host` to the mixer, restrict the input, and
set `station_id`. A fresh UDPSEC relation has no trusted mixer key, so its
automatic first start fails preflight by design; installation alone does not
create a working relation.

### `nmea_sproxy` relations

The init script starts one procd instance per relation:

| Relation | Configuration |
| --- | --- |
| Singleton | `/etc/nmea_sproxy/config.yaml` |
| Named relation `<name>` | `/etc/nmea_sproxy/instances/<name>.yaml` |

Every regular `*.yaml` file in `instances/` whose name matches
`[A-Za-z0-9][A-Za-z0-9_.-]*` becomes a named relation. Choose an unused name
and a unique UDP listener or serial device before creating one:

```sh
mkdir -p /etc/nmea_sproxy/instances
cp /etc/nmea_sproxy/config.yaml /etc/nmea_sproxy/instances/boat.yaml
vi /etc/nmea_sproxy/instances/boat.yaml
/etc/init.d/nmea_sproxy restart
ubus call service list '{"name":"nmea_sproxy"}'
logread -e nmea_sproxy
```

- Adding, deleting, or renaming a relation file needs an init-service restart;
  there is no per-relation enable command.
- Do not name a relation `instance1` while the singleton is active; procd uses
  that internal name for the unnamed singleton, and such a file is skipped.
- Only `/etc/nmea_sproxy/config.yaml` is a package conffile. Named relation
  files and keys are operator files.
- OpenWrt 25.12 has no Python `setproctitle` package, so relations are
  identified by their procd instance names rather than process titles.

### Per-relation preflight

Before registering a relation with procd, the init script loads its
configuration and, for UDPSEC output, ensures the station identity and loads
the trusted mixer key. The station identity is created only when both canonical
key files are absent; partial, invalid, or mismatched material fails closed.

A relation that fails is skipped, and the others still start:

```text
Configuration preflight failed; service not started: <detail>
Skipping singleton relation after failed preflight: /etc/nmea_sproxy/config.yaml
Started 1 of 2 configured nmea_sproxy relations; invalid relations were skipped
No nmea_sproxy relations started; all 1 configured relations were invalid
```

Startup fails only when no relation is valid. Preflight checks configuration
and UDPSEC identity and trust; it does not prove that a UDP address can be bound
or that a serial device is free. Because a missing trust anchor is caught before
launch, procd does not respawn a relation that could never establish trust.

## Provision UDPSEC trust

Two unrelated trust domains are involved: the **APK repository key** that
authenticates packages, and the **UDPSEC endpoint identities** that
authenticate the mixer and stations to each other. Endpoint identities are
generated locally and never leave their host.

| Endpoint | Private key | Public key |
| --- | --- | --- |
| `aismixer` | `/etc/aismixer/keys/aismixer_private.pem` | `/etc/aismixer/keys/aismixer_public.pem` |
| `nmea_sproxy` station | `/etc/nmea_sproxy/keys/station_private.pem` | `/etc/nmea_sproxy/keys/station_public.pem` |

For one station-to-mixer relation, provision both directions through a channel
you trust:

1. **Trust the mixer on the station.** Copy only the mixer's public key to the
   station's `remote_public_key` path, by default
   `/etc/nmea_sproxy/keys/aismixer_public.pem`. Never copy a private key.
2. **Get the station's public value.** Check `ls -l /etc/nmea_sproxy/keys/`.
   The automatic first start may already have created the station pair. If it
   exists, print the value without changing the private key:
   ```sh
   /usr/bin/python3 /usr/lib/aismixer/tools/aismixer_keys.py station \
     --keys-dir /etc/nmea_sproxy/keys \
     --station-id boat_001 \
     --repair-public
   ```
   If neither station file exists, run the same command without
   `--repair-public` to generate the pair.
3. **Authorize the station on the mixer.** Add the printed value to the
   mixer's `/etc/aismixer/authorized_keys.yaml` under the station's exact
   `station_id`, then restart the mixer:
   ```yaml
   authorized_clients:
     - name: boat_001
       pubkey: <compressed-public-key-base64>
   ```
4. **Start the station** with `/etc/init.d/nmea_sproxy restart` and look for
   `Mutual ECDHE session confirmed.` in `logread -e nmea_sproxy`.

Trust material is never fetched, enrolled, or exchanged automatically. Explicit
plain-UDP output needs none of these keys. See the
[`nmea_sproxy` identity and trust guide](https://github.com/iliyan85/aismixer/blob/main/nmea_sproxy/README.md#-identity-and-trust)
and [Security Model](Security-Model#keys-and-manual-trust).

## Physical serial input

`nmea_sproxy` reads serial devices through pySerial, including USB receivers
that the kernel exposes as serial TTYs. It does not implement USB drivers.

| Connection | Typical device | Driver |
| --- | --- | --- |
| Native UART | `/dev/ttyS*` or another platform-specific TTY | Platform UART support |
| USB CDC ACM | `/dev/ttyACM*` | CDC ACM kernel support (`kmod-usb-acm`) |
| USB-UART adapter (FTDI, CP210x, CH34x) | `/dev/ttyUSB*` | The chipset's USB-serial kernel module |

```yaml
input:
  type: serial
  port: /dev/ttyACM0       # use the device actually present
  baudrate: 38400
  bytesize: 8
  parity: N
  stopbits: 1
  read_timeout: 1.0
  reconnect_delay: 5
  max_line_bytes: 4096
```

### Kernel-driver handling

A required driver may be built into the image, already installed, or available
as the matching OpenWrt `kmod` package; USB ports alone do not imply CDC ACM
support. For a CDC ACM receiver:

```sh
apk info -e kmod-usb-acm || apk add kmod-usb-acm
```

When the driver is present, hotplug and kmodloader handle loading and binding;
manual `modprobe` at boot is not part of the normal setup. `kmod-usb-acm` is
conditional hardware support, not a dependency: UDP input and native UARTs do
not need it.

### Serial-device names

`/dev/ttyACM0` or `/dev/ttyUSB0` is the device the kernel created.
`/dev/serial/by-id/...` is a userspace alias common on full Linux
distributions, but OpenWrt does not guarantee it. Check what exists:

```sh
dmesg | tail -n 30
logread | tail -n 30
ls -l /dev/ttyACM* /dev/ttyUSB* 2>/dev/null
```

Numbering such as `ttyACM0` versus `ttyACM1` is not persistent when several
similar devices are attached; confirm the mapping after hardware or boot-order
changes.

### Optional raw serial verification

pySerial is already installed with `nmea_sproxy`, so it is the simplest bounded
raw-input check. Stop any relation using the device first, and substitute the
real path:

```sh
python3 - <<'PY'
import serial

ser = serial.Serial(
    port="/dev/ttyACM0",
    baudrate=38400,
    bytesize=8,
    parity="N",
    stopbits=1,
    timeout=2.0,
)

for _ in range(20):
    line = ser.readline()
    if line:
        print(line.decode("ascii", errors="replace").rstrip())

ser.close()
PY
```

`38400 8N1` is common for AIS receivers, but the receiver's own configuration
is authoritative. Seeing `!AIVDM` or `!AIVDO` lines verifies the receiver, TTY,
and pySerial path independently of `nmea_sproxy`. For optional diagnostics,
`apk add coreutils-stty` provides `stty -F /dev/ttyACM0 -a`; it is not a
runtime dependency.

### Non-TTY USB devices

A receiver that uses a vendor-specific USB protocol and is not exposed as a
serial TTY cannot be read by the current pySerial input. It needs an operating
system driver that exposes a serial device, or a different input backend that
does not exist today.

## Startup on resource-constrained targets

Cold-starting Python and importing cryptographic and parser modules from flash
or extroot can make `aismixer`, `nmea_sproxy`, or `aismixerctl` take a few
seconds to start. This is start-up latency, not a per-packet cost, and page
cache may make later launches faster. It is not a throughput or capacity
benchmark.

## Validation status

The `mips_24kc` deployment path of the published package line has been
validated end to end:

```text
physical AIS serial source
  -> nmea_sproxy
  -> authenticated UDPSEC
  -> aismixer UDPSEC ingress, processing, and egress
  -> aismixerctl runtime control and statistics
  -> procd service operation
```

The run showed no processing failures or queue backpressure. It was a
functional and operational validation, not a throughput or capacity benchmark,
and it does not guarantee behaviour on every `mips_24kc` device.

## Operational checks

```sh
apk list -I | grep -E '^(aismixer|nmea_sproxy)'
/etc/init.d/aismixer status
/etc/init.d/nmea_sproxy status
ubus call service list '{"name":"nmea_sproxy"}'
logread -e aismixer
logread -e nmea_sproxy
ls -l /run/aismixer/control.sock
aismixerctl status
```

These show the installed package revisions, the procd service state, the running
relations, start-up, preflight, and runtime messages, and whether the control
socket exists and answers. A deliberately disabled control socket is a valid
configuration; the last two checks then fail as expected. Symptom-oriented help
is in [Troubleshooting](Troubleshooting#openwrt-packages).

## Updates and removal

Refresh metadata and update only the AISMixer packages installed on the device:

```sh
apk update
apk add --upgrade aismixer
apk add --upgrade nmea_sproxy
```

- `aismixer-common` is upgraded together with the services that pin it.
- The upgrade hook stops and starts the service even if it was manually
  stopped, while keeping its boot enable or disable state.
- Declared conffiles keep operator configuration. Endpoint keys and named
  relation files are operator files and are not replaced by an upgrade.
- Do not use a global `apk upgrade` as an AISMixer update procedure.
- `apk del aismixer` or `apk del nmea_sproxy` stops, disables, and removes the
  service. There is no project-specific purge contract, so back up
  `/etc/aismixer` or `/etc/nmea_sproxy`, including keys, before removal.

A later package release that contains the current UDPSEC work will change the
wire format. When it is published, upgrade the mixer and all of its stations in
the same maintenance window.

## Package boundaries

The packages provide signed APK distribution, procd integration, independent
installation of `aismixer` and `nmea_sproxy`, a singleton plus named
`nmea_sproxy` relations, per-relation preflight, and local identity generation.
They do not provide UCI configuration, a native runtime, or a dedicated non-root
service account; the services run as root. Routing semantics, including legacy
fan-out and named routes, are the same as on other platforms (see
[Routing Engine](Routing-Engine)).

## Further documentation

- [Quick Start](Quick-Start)
- [Secure UDP and `nmea_sproxy`](Secure-UDP-and-nmea-sproxy)
- [UDPSECv2 Secure Transport](UDPSECv2)
- [Release and Compatibility](Release-and-Compatibility)
- [Troubleshooting](Troubleshooting)
- [Configuration and Examples](Configuration)
- [README: OpenWrt 25.12](https://github.com/iliyan85/aismixer/blob/main/README.md#-openwrt-2512)
- [`nmea_sproxy` guide: OpenWrt](https://github.com/iliyan85/aismixer/blob/main/nmea_sproxy/README.md#-openwrt)
- [OpenWrt package recipe](https://github.com/iliyan85/aismixer/blob/main/packaging/openwrt/aismixer/Makefile)
- Packaged starting configurations:
  [`aismixer`](https://github.com/iliyan85/aismixer/blob/main/packaging/openwrt/aismixer/files/config.yaml)
  and [`nmea_sproxy`](https://github.com/iliyan85/aismixer/blob/main/packaging/openwrt/aismixer/files/nmea_sproxy.config.yaml)
  (the `main` copies; the recipe is unchanged since the `0.2.1-r4` build)
