# Quick Start

This page gets a first deployment working: one `aismixer` with a plain UDP
input and a UDP output, then optionally one UDPSEC station. Deeper detail is on
the linked pages.

## Choose a deployment

| Goal | Platform | Install from | Page |
| --- | --- | --- | --- |
| Run the mixer | Debian, Ubuntu, Raspberry Pi OS with systemd | Repository checkout | This page, then [Installation and Operations](Installation-and-Operations) |
| Run a station proxy next to a receiver | Debian-family host such as a Raspberry Pi | The same repository checkout | [Secure UDP and `nmea_sproxy`](Secure-UDP-and-nmea-sproxy) |
| Run the mixer or a station proxy on a router | OpenWrt 25.12 (`x86_64`, `mips_24kc` feeds) | Signed APK feed | [OpenWrt Deployment](OpenWrt-Deployment) |
| Try it without installing | Any host with Python 3 | Checkout, foreground | [Evaluate from a checkout](#evaluate-from-a-checkout) |

> **Version check.** v0.3.0, the latest tagged release, includes UDPSECv2
> session continuity. A fresh `git clone` runs current `main`, which can move
> ahead of it; `git checkout v0.3.0` before the installer pins the release. The
> OpenWrt feeds (`x86_64`, `mips_24kc`) publish `0.3.0-r1` packages, a package
> revision of the v0.3.0 source. v0.3.0 does not interoperate over UDPSEC with
> v0.2.1 or OpenWrt `0.2.1-r4`: keep both ends of every UDPSEC relation on the
> same release line, and upgrade or roll them back together. See
> [Release and Compatibility](Release-and-Compatibility).

## 1. Install the mixer

On a systemd-based Debian-family host:

```bash
sudo apt install python3-setproctitle python3-yaml python3-cryptography
git clone https://github.com/iliyan85/aismixer
cd aismixer
./install.sh
```

The installer runs as root or through `sudo`, stops early if a dependency is
missing, and:

- installs the runtime under `/opt/aismixer` and the CLI as
  `/usr/local/bin/aismixerctl`;
- seeds `/etc/aismixer/config.yaml`, `udp_alias_map.yaml`, and an empty
  `authorized_keys.yaml` only where they do not already exist;
- preserves existing configuration and keys; and
- enables `aismixer.service` at boot but does **not** start it.

## 2. Write a minimal configuration

The seeded configuration listens broadly without allow-lists. Replace
`/etc/aismixer/config.yaml` with a deliberate one before the first start
(`sudoedit /etc/aismixer/config.yaml`):

```yaml
station_id: mixstation_1

udp_inputs:
  - id: roof_receiver
    listen_ip: "0.0.0.0"
    listen_port: 17778
    allow_from:
      - 192.0.2.15      # the AIS receiver or application sending UDP
      - 127.0.0.1       # local smoke test below

forwarders:
  - id: local_display
    host: 127.0.0.1
    port: 19000
```

All addresses and ports are examples; choose your own. Without a `routing:`
section, `aismixer` runs in legacy fan-out mode: it deduplicates globally and
sends every accepted sentence to every forwarder. `allow_from` complements, but
does not replace, the host firewall.

Start and watch it:

```bash
sudo systemctl start aismixer
sudo systemctl status aismixer
sudo journalctl -u aismixer -f
```

## 3. Smoke test

In one terminal on the mixer host, listen on the forwarder port (OpenBSD
netcat syntax, Debian package `netcat-openbsd`):

```bash
nc -lu 127.0.0.1 19000
```

In another, send one AIS sentence to the input:

```bash
printf '!AIVDM,1,1,,A,13u?etPv2;0n:dDPwUM1U1Cb069D,0*24\r\n' | nc -u -w1 127.0.0.1 17778
```

The listener prints the sentence with an `aismixer` TAG block in front of it,
carrying `s:mixstation_1` and a `c:` timestamp. Sending the identical sentence
again within 30 seconds prints nothing: that is deduplication. If nothing
arrives, see [Troubleshooting](Troubleshooting#no-input-traffic).

## 4. Add a UDPSEC station (optional)

UDPSEC authenticates the station and the mixer to each other and encrypts the
link. It needs a secure listener on the mixer, an `nmea_sproxy` on the station,
and manual exchange of public keys. Install both ends from the **same**
release line, for example two checkouts of the same revision, or a v0.3.0
checkout with OpenWrt `0.3.0-r1` packages.

### On the mixer

Add a secure listener to `/etc/aismixer/config.yaml`:

```yaml
sec_inputs:
  - listen_ip: "0.0.0.0"
    listen_port: 17779
```

Restart `aismixer`. With secure ingress configured and no server identity
present, it creates `/etc/aismixer/keys/aismixer_private.pem` and
`aismixer_public.pem`. Copy only `aismixer_public.pem` to the station through a
trusted channel.

### On the station

```bash
sudo apt install python3-setproctitle python3-yaml python3-cryptography python3-serial
git clone https://github.com/iliyan85/aismixer
cd aismixer
./nmea_sproxy/install.sh
sudo python3 /opt/nmea_sproxy/tools/aismixer_keys.py station \
  --keys-dir /etc/nmea_sproxy/keys \
  --station-id boat_001
```

The key tool creates the station identity and prints its compressed public
value. If it reports that the key files already exist, do not add `--force`,
which replaces the identity; rerun the same command with `--repair-public`,
which keeps the private key and prints its public value. Install the mixer key as `/etc/nmea_sproxy/keys/aismixer_public.pem`,
then edit the relation in `/etc/nmea_sproxy/config.yaml`:

```yaml
input:
  type: udp
  listen_ip: "127.0.0.1"   # local receiver software sends UDP here
  listen_port: 50000

output:
  type: udpsec
  host: mixer.example.net
  port: 17779              # must equal the mixer's sec_inputs listen_port

station_id: boat_001
```

Keep the seeded key paths and timing values in the same file; for a busy
station, see the `session_refresh_interval` note in
[UDPSECv2: replay protection](UDPSECv2#replay-protection).

> **Ports are operator-chosen.** This Wiki and the v0.3.0 seeded
> configurations use `17779` as the UDPSEC port on both ends and `17778` for
> plain UDP; these are project-chosen, configurable values, not registered
> ports. Configurations seeded before v0.3.0 used `17777` on stations and
> `19999` on the mixer. The Debian updaters keep existing files; OpenWrt keeps
> edited ones but may replace a never-edited one with the incoming default, so
> check both ends after an upgrade or rollback. Whatever port you choose, set
> `output.port` on every station to the mixer's actual `sec_inputs` port.

For a serial or USB receiver, use an `input.type: serial` mapping instead; see
[Secure UDP and `nmea_sproxy`](Secure-UDP-and-nmea-sproxy#inputs).

### Authorize and start

On the mixer, add the station's printed public value to
`/etc/aismixer/authorized_keys.yaml` under the same name, then restart
`aismixer`:

```yaml
authorized_clients:
  - name: boat_001
    pubkey: <compressed-public-key-base64>
```

On the station (clock synchronized with NTP first):

```bash
sudo systemctl start nmea_sproxy.service
sudo journalctl -u nmea_sproxy.service -f
```

Success is `Mutual ECDHE session confirmed.` on the station and
`[+] Confirmed secure session for boat_001 @ ...` on the mixer. The station's
traffic then has the routing identity `udpsec:boat_001`. Do not start an
incomplete UDPSEC configuration: the unit restarts automatically and can loop
on a persistent trust error.

## 5. Inspect the running mixer (optional)

Local control is off by default on Debian-family installs. Enable it in
`/etc/aismixer/config.yaml` and restart:

```yaml
control:
  unix:
    enabled: true
    socket_path: /run/aismixer/control.sock
    socket_mode: "0660"
```

```text
sudo aismixerctl
aismixerctl> status
aismixerctl> show statistics inputs
aismixerctl> show statistics outputs
aismixerctl> exit
```

See [Runtime Routing Control](Runtime-Routing-Control).

## Evaluate from a checkout

From the repository root, `python3 aismixer.py` runs the mixer in the
foreground. It reads `/etc/aismixer/config.yaml` when that file exists and
otherwise `config.yaml` in the current directory. The checkout's sample
`config.yaml` enables a UDPSEC listener, which needs a valid server identity
before startup; for a quick plain-UDP trial, use a configuration without
`sec_inputs`, such as the one in step 2. `nmea_sproxy` runs manually with
`python3 nmea_sproxy/nmea_sproxy.py --config <file>`, including on Windows with
a `COMx` serial port.

## Next steps

- [Configuration](Configuration) and [Routing Engine](Routing-Engine) — named
  targets, zones, and routes
- [Installation and Operations](Installation-and-Operations) — updates,
  uninstall, named proxy instances, serial devices
- [UDPSECv2 Secure Transport](UDPSECv2) and
  [Mobile Session Continuity](Mobile-Session-Continuity)
- [Security Model](Security-Model) — what UDPSEC does and does not prove
- [Troubleshooting](Troubleshooting)
- Canonical [README](https://github.com/iliyan85/aismixer/blob/main/README.md)
  and [`nmea_sproxy` operator guide](https://github.com/iliyan85/aismixer/blob/main/nmea_sproxy/README.md)
