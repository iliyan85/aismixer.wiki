# Installation and Operations

This page documents the conventional-Linux installed layout and systemd
lifecycle behavior for `aismixer` and `nmea_sproxy`. OpenWrt 25.12 uses APK
packages and procd; see [OpenWrt Deployment](OpenWrt-Deployment).

## `aismixer` Layout

Installed `aismixer` files use:

```text
/opt/aismixer
/etc/aismixer
/etc/aismixer/keys
/etc/systemd/system/aismixer.service
/usr/local/bin/aismixerctl
/run/aismixer
```

The repository-managed systemd unit contains:

```text
Description=AISMixer Service
RuntimeDirectory=aismixer
RuntimeDirectoryMode=0755
```

It does not define `User=`, `Group=`, `DynamicUser=`, or a dedicated service account.

The system service therefore uses the system manager's default account unless an operator supplies a unit override. With the default root-owned runtime directory and a `0660` control socket, access may effectively be root-only until the operator deliberately defines ownership or group policy.

`/run/aismixer` is temporary runtime state. systemd creates it before the installed service starts and removes it after service stop.

## `aismixer` Lifecycle Scripts

The scripts are root/sudo aware. Root runs privileged operations directly. A non-root user uses `sudo` when available. A non-root user without `sudo` receives an early error.

`install.sh`:

- installs runtime files to `/opt/aismixer`;
- installs the repository-managed unit to `/etc/systemd/system/aismixer.service`;
- installs `/usr/local/bin/aismixerctl`;
- preserves existing `/etc/aismixer/config.yaml` and `/etc/aismixer/udp_alias_map.yaml`;
- preserves existing server keys;
- creates `authorized_keys.yaml` only when missing;
- reloads systemd;
- enables but does not start the `aismixer` service.

`update.sh`:

- refreshes installed runtime files;
- refreshes the systemd unit and `aismixerctl` wrapper;
- does not modify `/etc/aismixer`;
- reloads systemd;
- restarts the `aismixer` service.

`uninstall.sh`:

- stops and disables the `aismixer` service when present;
- removes `/opt/aismixer`, the unit, and `/usr/local/bin/aismixerctl`;
- preserves `/etc/aismixer` by default;
- removes `/etc/aismixer`, including configuration and keys, only with `--purge-config`.

## `aismixer` Operations

Run directly from the main repository:

```bash
python3 aismixer.py
```

Installed service workflow:

```bash
bash ./install.sh
sudo systemctl start aismixer
sudo systemctl status aismixer
```

The optional runtime control socket remains disabled unless `control.unix.enabled: true` is configured. See [Runtime Routing Control](Runtime-Routing-Control).

## nmea_sproxy Layout

Installed `nmea_sproxy` files use:

```text
/opt/nmea_sproxy
/etc/nmea_sproxy
/etc/nmea_sproxy/config.yaml
/etc/nmea_sproxy/instances
/etc/nmea_sproxy/keys
/etc/systemd/system/nmea_sproxy.service
/etc/systemd/system/nmea_sproxy@.service
```

The singleton service reads `/etc/nmea_sproxy/config.yaml`.

Template instances read:

```text
/etc/nmea_sproxy/instances/<operator-name>.yaml
```

## nmea_sproxy Lifecycle Scripts

`nmea_sproxy/install.sh`:

- installs runtime files to `/opt/nmea_sproxy`;
- installs the shared `core/network_policy.py`, `core/udpsec_crypto.py`, and
  `core/udpsec_protocol.py` modules required by the installed proxy layout;
- creates `/etc/nmea_sproxy`, `/etc/nmea_sproxy/instances`, and `/etc/nmea_sproxy/keys`;
- preserves existing singleton config and keys;
- generates or repairs station public key material without overwriting an existing private key;
- installs singleton and template systemd units;
- enables only the singleton service;
- starts no services automatically.

`nmea_sproxy/update.sh` refreshes runtime, shared network-policy and UDPSEC
modules, and unit files; reloads systemd; leaves `/etc/nmea_sproxy` untouched;
and does not restart singleton or template instances automatically. Manually
run proxy processes are likewise not restarted.

`nmea_sproxy/uninstall.sh` stops/disables services, removes runtime and unit files, and preserves `/etc/nmea_sproxy` by default. Use `--purge-config` to remove configuration and keys.

The repository-managed proxy units likewise do not set `User=`, `Group=`, or `DynamicUser=`. A future non-root account would also need permission to open any configured serial device and read required key material.

## Coordinated UDPSEC Cutover

Authenticated ephemeral P-256 ECDHE UDPSEC is an atomic endpoint cutover. The
v0.2.0 wire handshake is intentionally incompatible with v0.1.0.
Deploy or update both `aismixer` and `nmea_sproxy` before expecting the secure
relation to operate; a rolling interval with one old endpoint and one current
endpoint has no compatibility path.

The `aismixer` update script, `update.sh`, restarts the mixer after refreshing
its installed runtime.
`nmea_sproxy/update.sh` does not restart proxy services. A practical sequence
is therefore:

1. plan a secure-ingress interruption;
2. deploy the matching current `aismixer` and proxy runtime files;
3. let the `aismixer` update complete its restart;
4. explicitly restart every affected `nmea_sproxy` singleton, template, or
   manually run process; and
5. verify a confirmed session and accepted secure data.

Normal install and update operations preserve the existing long-term identity
keys, trusted public keys, and `/etc` configuration. These files remain
compatible with the current exchange. The runtime performs no automatic
downgrade, old/new handshake negotiation, or conversion to plain UDP.

If an operator must roll back, treat both endpoints as one compatibility unit
and roll back their runtime code together. Plain UDP remains only a separately
configured trusted-deployment choice, not a UDPSEC recovery mechanism.

## Operational boundaries

- Neither installer creates durable processing state.
- Runtime routing and UDPSEC replay, pending, active, and private nonce state
  are lost at restart.
- Runtime queue, processor, egress-operation, and traffic counters are
  process-local and restart from zero with a new service process.
- The control socket is opt-in, POSIX-only, and authorized by filesystem permissions.
- Install/update do not make the optional deduplication or assembler capacities YAML-configurable.

See [Operational Boundaries](Known-Limitations), [UDPSEC Security and State](Security-Model), and the retained [Operations and Deployment](Operations-and-Deployment) URL.
