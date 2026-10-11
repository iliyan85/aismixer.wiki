# Secure UDP and nmea_sproxy

`nmea_sproxy` is AISMixer's station-side proxy. It runs next to an AIS
receiver, reads **one** local UDP or serial input, and sends the AIS sentences
it finds to **one** network output: UDPSEC to an `aismixer` secure listener, or
explicitly configured plain UDP inside a trusted network.

> **Canonical guide.** The complete, maintained operator reference — every
> setting and default, commands, log lines, and the troubleshooting table — is
> the [`nmea_sproxy` README](https://github.com/iliyan85/aismixer/blob/main/nmea_sproxy/README.md).
> This page explains the role, topology, and deployment choices around it.

The protocol itself is described in [UDPSECv2 Secure Transport](UDPSECv2) and
[Mobile Session Continuity](Mobile-Session-Continuity). UDPSEC behaviour below
is that of v0.3.0, also shipped in the OpenWrt `0.3.0-r1` packages; the v0.2.1
line and the OpenWrt `0.2.1-r4` packages differ and do not interoperate with
it, so upgrade and roll back each mixer and its stations together (see
[Release and Compatibility](Release-and-Compatibility)).

## Role and topology

```text
physical AIS receiver --serial / USB virtual serial--+
                                                     |
receiver software or LAN receiver --UDP--------------+
                                                     v
                                     nmea_sproxy (one relation)
                                       |                     |
                          UDPSEC (authenticated,     plain UDP (trusted
                          encrypted, any network)    LAN or VPN only)
                                       |                     |
                          aismixer sec_inputs     aismixer udp_inputs or
                                                  another UDP consumer
```

| `nmea_sproxy` does | `nmea_sproxy` does not |
| --- | --- |
| Read one UDP listener or one serial device | Combine several inputs or fan out to several outputs |
| Extract bare `!..VDM` / `!..VDO` sentences | Assemble multipart AIS |
| Send each sentence as one UDPSEC DATA message or one plain datagram | Deduplicate |
| Authenticate the mixer and be authenticated by it (UDPSEC) | Route or select `aismixer` targets |
| Keep its session alive, answer path challenges, refresh keys when configured | Decide path migration; the mixer owns that decision |
| Pin one resolved mixer address for the process lifetime | Buffer, retransmit, or replay NMEA |
| | Preserve ingress TAG blocks or add TAG metadata |
| | Fall back from UDPSEC to plain UDP |

Multipart assembly, deduplication, TAG policy, and routing happen in
`aismixer`. The mixer identifies UDPSEC traffic by the authenticated station
(`udpsec:<station_id>`), so relations that must be routed or labelled
separately need separate station identities.

## One relation per process

Each process, systemd instance, or procd relation is exactly one
`input -> output` relation. Run another one for every additional receiver or
destination. Two relations must not use the same UDP listener or serial
device; neither systemd nor procd checks this in advance, and the conflict
shows up as a runtime failure.

## Inputs

### UDP

```yaml
input:
  type: udp
  listen_ip: "192.0.2.20"
  listen_port: 50000
  allow_from:
    - 192.0.2.15
```

`allow_from` takes literal IP addresses or CIDR networks: omitted means every
source is accepted, `[]` denies everything. It is an application filter, not
authentication, and does not replace a firewall. Receives are bounded to 4096
bytes per datagram.

### Serial and USB virtual serial

```yaml
input:
  type: serial
  port: /dev/serial/by-id/<receiver-specific-name>
  baudrate: 38400
  bytesize: 8
  parity: N
  stopbits: 1
  read_timeout: 1.0
  reconnect_delay: 5
  max_line_bytes: 4096
```

The values shown other than `port` are the defaults. `port` is passed to
pySerial unchanged: `/dev/ttyUSB0`, `/dev/ttyACM0`, `/dev/serial/by-id/...`, or
a Windows name such as `COM3`. USB receivers work when the operating system
exposes them as a serial device; `nmea_sproxy` has no USB stack of its own.

- CR, LF, and CRLF end a line; overlong lines are discarded through the next
  line end.
- A device or read failure clears partial framing and retries the same path
  after `reconnect_delay`.
- The reader queue holds 256 complete lines and drops the oldest when full,
  so serial input is not lossless.

### What is forwarded

Each datagram or serial line is scanned for every `!<talker>VDM` or
`!<talker>VDO` sentence ending in an uppercase `*HH` checksum-shaped suffix, for
the talkers `AI`, `AB`, `AD`, `AN`, `AR`, `AS`, `AT`, `AX`, and `BS`. The
checksum value is not calculated. Each match is forwarded on its own; ingress
TAG blocks, prefixes, surrounding bytes, and line terminators are removed, and
non-matching input is discarded silently.

## Outputs

### UDPSEC

```yaml
output:
  type: udpsec
  host: mixer.example.net
  port: 17779        # the mixer's sec_inputs listen_port
```

UDPSEC output activates station identity, mixer trust, the authenticated
handshake, encryption, replay protection, and liveness. Invalid identity or
trust prevents the relation from starting. `17779` is the project-chosen,
configurable UDPSEC port: since v0.3.0 the `nmea_sproxy` templates, the mixer's
seeded configuration, and the OpenWrt `0.3.0-r1` seeds all use it. The v0.2.1
line and the `0.2.1-r4` seeds used `17777` on stations and `19999` on the
mixer. Existing configuration files keep their ports across an upgrade, but a
never-edited OpenWrt conffile may be replaced by the incoming default (and
moved back on rollback). Always set `output.port` to your mixer's actual
listener and check both ends after every upgrade or rollback.

### Explicit plain UDP

```yaml
output:
  type: udp
  host: 192.168.10.20
  port: 17778        # an aismixer udp_inputs port or another UDP consumer
```

> **Warning:** plain UDP is unauthenticated and unencrypted. Use it only inside
> a controlled LAN, VPN, or equivalent boundary.

Each match becomes one datagram. No `station_id` is sent; the receiving mixer
identifies the source from its own plain-UDP listener policy (input `id`, alias
map, or remote IP). Plain UDP needs no keys and has no liveness exchange.

### Endpoint behaviour

- `host` and `port` are required. The destination is resolved once at startup
  and pinned for the process lifetime; a DNS change needs a restart.
- The source port is chosen by the operating system.
- Optional `source_ip` must be a literal local address and fixes the address
  family. Without it, an IPv6 literal destination selects IPv6 and every other
  destination, including a hostname, resolves as IPv4.
- In UDPSEC mode the proxy accepts replies only from the pinned mixer address.

## Configuration

Use explicit `input:` and `output:` mappings for every new configuration. The
older top-level form (UDP listener fields at the top level, and
`remote_host`/`remote_port` for UDPSEC) is still accepted with deprecation
notices, but explicit mappings never borrow deprecated values. A legacy-form
file without `remote_port`, an empty file, or a run with no configuration file
uses the built-in destination port: `17779` in v0.3.0, `19999` in v0.2.1.

The configuration file is chosen in this order: `--config PATH`, the
`NMEA_SPROXY_CONFIG` environment variable, `/etc/nmea_sproxy/config.yaml`,
`config.yaml` beside `nmea_sproxy.py`, then built-in defaults. An explicitly
selected file must exist. Relative key paths resolve from the configuration
file's directory.

UDPSEC timing settings, all in seconds:

| Setting | Default | Effect |
| --- | ---: | --- |
| `keepalive_interval` | 30 | Interval between keepalive pings; also sets the retry interval `min(5, keepalive_interval)` |
| `peer_timeout` | 90 | Time without authenticated evidence before a fresh handshake |
| `session_refresh_interval` | 0 | In-session key-epoch refresh interval; `0` disables it |
| `reconnect_delay` | 5 | Wait after a failed handshake, a socket error, a peer close, or a `peer_timeout` with no ping outstanding |

The full settings table, including `station_id` and key paths, is in the
[canonical guide](https://github.com/iliyan85/aismixer/blob/main/nmea_sproxy/README.md#settings-and-defaults).

## Identity and trust

Three things are kept separate:

| Item | Where | Purpose |
| --- | --- | --- |
| Station identity | `station_private.pem` and `station_public.pem` on the station | Proves the station to the mixer |
| Trust in the mixer | `aismixer_public.pem` on the station (`remote_public_key`) | Verifies the mixer's handshake signature |
| Station authorization | `authorized_keys.yaml` on the mixer | Maps `station_id` to the station's public value |

Provisioning workflow:

1. **Create the station identity** where both station files are absent:
   ```bash
   sudo python3 /opt/nmea_sproxy/tools/aismixer_keys.py station \
     --keys-dir /etc/nmea_sproxy/keys --station-id boat_001
   ```
   On OpenWrt the tool is `/usr/lib/aismixer/tools/aismixer_keys.py`, run as
   root without `sudo`. It prints the compressed public value the mixer needs
   and refuses to overwrite existing material. If the pair already exists (on
   OpenWrt the package's first start normally creates it), print its public
   value with the same command plus `--repair-public`; never use `--force` on
   a valid identity.
2. **Trust the mixer:** obtain the mixer's public key
   (`/etc/aismixer/keys/aismixer_public.pem`) through an authenticated channel
   and install it as `remote_public_key`. No tooling ever downloads, exchanges,
   or repairs this trust key.
3. **Authorize the station** on the mixer under the exact `station_id`, then
   restart `aismixer`:
   ```yaml
   authorized_clients:
     - name: boat_001
       pubkey: <compressed-public-key-base64>
   ```
4. **Start the relation** and look for `Mutual ECDHE session confirmed.`

Key rules:

- When UDPSEC starts with the canonical key paths and **both** station files
  are absent, the proxy may create the pair itself; a missing half, malformed
  or non-P-256 material, or a mismatched pair fails closed without repair.
  Custom or legacy key paths must already hold a usable key.
- `--repair-public` prints the station's public value. With a matching pair it
  rewrites neither key and only resets their modes (`0600` and `0644`); a
  missing or mismatched `station_public.pem` is rewritten from the private key,
  so use it only when the private key is known to be the intended identity.
- Replacing `station_private.pem` changes the station identity and requires
  new authorization on the mixer.
- Never copy a station private key to the mixer. Repository example keys are
  not deployment trust material.

## Session behaviour from the station's side

| Event | What the station does | Session |
| --- | --- | --- |
| Start or reconnect | Signed handshake; waits up to 5 seconds for the mixer's signed reply; confirms keys with an encrypted ping | New |
| Lost ping or pong, short outage, interface switch on the same public address | Retransmits the outstanding ping; drops sentences whose send failed | Kept while authenticated evidence returns within `peer_timeout` |
| New public address or port while the session is alive | Keeps forwarding; answers the mixer's path challenges | Kept; the mixer moves its replies after proof |
| `session_refresh_interval` reached | Renews keys inside the session | Kept |
| No evidence for `peer_timeout`, mixer restart, expired session, or mixer close | Fresh signed handshake | New |

Clocks must agree within 30 seconds for a handshake to succeed. UDPSEC never
falls back to plain UDP and never buffers or resends NMEA.

## Running `nmea_sproxy`

| Platform | Service model | Configuration |
| --- | --- | --- |
| Debian, Ubuntu, Raspberry Pi OS | systemd singleton `nmea_sproxy.service` | `/etc/nmea_sproxy/config.yaml` |
| | systemd named instances `nmea_sproxy@<name>.service` | `/etc/nmea_sproxy/instances/<name>.yaml` |
| OpenWrt 25.12 | procd singleton plus one named relation per `/etc/nmea_sproxy/instances/*.yaml` file | same paths |
| Manual, including Windows | Foreground process | `python3 nmea_sproxy.py --config <file>` |

Instance names are operator labels, not protocol identities. Installation,
updates, and instance management are covered in
[Installation and Operations](Installation-and-Operations#nmea_sproxy-on-debian-family-hosts)
and [OpenWrt Deployment](OpenWrt-Deployment#nmea_sproxy-relations).

## Raspberry Pi and edge hosts

- Synchronize the clock with NTP before UDPSEC starts. A board without a
  real-time clock can boot far from real time, and a handshake outside the
  30-second window then fails as if the mixer were unreachable.
- Prefer `/dev/serial/by-id/...` paths, and give each receiver exactly one
  relation.
- A fast serial feed can lose lines while input is paused after a local send
  error, because the 256-line queue drops the oldest entries. With the default
  5-second retry interval, a feed above about 50 lines per second can overflow
  it during one pause.
- Keepalives and mobile continuity are designed for cellular hotspots and
  CGNAT. Same-path recovery has field evidence from an earlier development
  build; path migration has so far been shown only in tests over a simulated
  network (see
  [Mobile Session Continuity](Mobile-Session-Continuity#evidence-boundary)).
  Keep plain UDP for trusted LANs and VPNs.

## Logs and status

The proxy prints a `Runtime:` line about every 60 seconds with the input and
output modes, cumulative forwarded counts, and, for UDPSEC, the session label,
key epoch, local liveness state, the public address the mixer last observed,
and the committed path generation. Interpretation and the main log lines are in
[UDPSECv2: observing sessions](UDPSECv2#observing-sessions),
[Mobile Session Continuity](Mobile-Session-Continuity#telling-the-classes-apart),
and [Troubleshooting](Troubleshooting).

## Further documentation

- [Canonical `nmea_sproxy` operator guide](https://github.com/iliyan85/aismixer/blob/main/nmea_sproxy/README.md)
- [UDPSECv2 Secure Transport](UDPSECv2)
- [Mobile Session Continuity](Mobile-Session-Continuity)
- [OpenWrt Deployment](OpenWrt-Deployment)
- [Installation and Operations](Installation-and-Operations)
- [Network Endpoint Controls](Network-Endpoint-Controls)
- [Security Model](Security-Model)
- [Retained legacy page URL](UDPSEC-and-nmea_sproxy)
