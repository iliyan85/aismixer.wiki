# Troubleshooting

This page is organized by what an operator sees. It covers `aismixer`,
`nmea_sproxy`, UDPSEC sessions, and OpenWrt packages. Log lines quoted here are
the v0.3.0 wording, which the OpenWrt `0.3.0-r1` packages also print; the
v0.2.1 line and the `0.2.1-r4` packages may differ, especially for UDPSEC (see
[Release and Compatibility](Release-and-Compatibility)).

## First checks

| What | Debian / Raspberry Pi OS | OpenWrt |
| --- | --- | --- |
| Service state | `systemctl status aismixer`, `systemctl status nmea_sproxy.service` or `nmea_sproxy@<name>.service` | `/etc/init.d/aismixer status`, `/etc/init.d/nmea_sproxy status`, `ubus call service list '{"name":"nmea_sproxy"}'` |
| Logs | `journalctl -u aismixer -f`, `journalctl -u nmea_sproxy.service -f` | `logread -e aismixer`, `logread -e nmea_sproxy` |
| Routing and traffic | `aismixerctl status`, `aismixerctl show statistics inputs`, `aismixerctl show statistics outputs` (local control must be enabled) | same; the packaged configuration enables local control |

Both programs print a sparse `Runtime:` line about every 60 seconds,
independent of traffic volume and of `debug`:

```text
<timestamp> Runtime: rx[udp]=1200 pkts/96.00KiB accepted=1200 frames, rx[udpsec]=640 pkts/80.00KiB accepted=600 frames, processed=1800 calls, output=1750 msgs, queues processing=0/1024 egress=0/1, egress_ok=1750 egress_failed=0
Runtime: input=serial output=udpsec forwarded=640 messages / 51.20KiB session=8fb44452 epoch=0 peer=alive observed=192.0.2.10:41000 path_gen=0 age=28s
```

The first is the mixer: raw received packets per ingress kind, accepted
frames, processor calls, constructed output messages, queue depths, and local
egress results. The second is a UDPSEC station (see
[UDPSECv2: observing sessions](UDPSECv2#observing-sessions)). `nmea_sproxy`
does not log every forwarded sentence, and its `log_level` setting is not a
functional filter.

## Service does not start or restart-loops

Both systemd units use `Restart=always`, and procd respawns OpenWrt services,
so a persistent configuration or key error can become a restart loop.

1. Stop the unit.
2. Read the first error in the log.
3. If needed, run the program in the foreground with the exact same
   configuration, for example
   `sudo python3 /opt/nmea_sproxy/nmea_sproxy.py --config /etc/nmea_sproxy/config.yaml`.
4. Correct the error, then start the unit again.

Frequent configuration errors:

| Error area | Rule |
| --- | --- |
| `control.unix.socket_mode` | Must be a quoted, four-character octal string from `"0000"` to `"0777"`, such as `"0660"` |
| `control.unix` | `enabled` is required and must be a boolean; unknown fields are rejected |
| `allow_from` | Literal IP addresses or CIDR networks only; `null` is invalid; `[]` denies everything |
| `source_ip` | A literal local IP address; hostnames, CIDR, and `null` are invalid |
| `listen_port` | An integer; booleans are rejected |
| `g_id_digits` | A plain integer from 1 to 32 |
| `routing` | Unknown fields, unknown zones, and target names without a matching named forwarder are rejected |
| `nmea_sproxy` timing | Finite numbers of seconds, not strings or booleans; `keepalive_interval` and `peer_timeout` above zero |

Identity errors fail closed rather than replacing keys:

- **Mixer server identity** (UDPSEC configured): a partial, invalid, or
  mismatched key pair stops startup. If the private key is known to be the
  intended identity, repair only the public half:
  `sudo python3 /opt/aismixer/tools/aismixer_keys.py server --repair-public`.
  On OpenWrt the init script performs that repair itself, but refuses to
  replace a public key that has no private key.
- **Station identity**: a missing member of the pair, malformed material, or a
  mismatch stops the relation. Repair with `--repair-public` only when the
  retained `station_private.pem` is the intended identity. Replacing the
  private key changes the station's identity and needs new authorization on
  the mixer. On OpenWrt the first start after `apk add` normally creates the
  pair already, so the key tool's plain `station` command then refuses and
  suggests `--force`; never use `--force` on a valid identity, and print its
  public value with `--repair-public` instead.

## Listener bind failure

- Another process, another relation, or a duplicate listener entry already
  uses the address and port.
- `listen_ip` selects one address family. Configure separate entries when both
  IPv4 and IPv6 are needed, and make `source_ip` and destinations use the same
  family.
- The address is not assigned to this host.
- Two `nmea_sproxy` relations cannot share one UDP listener or serial device.
  Neither systemd nor procd checks this in advance.

## No input traffic

- **`rx[...]` stays at zero:** the sender is not reaching this listener.
  Check the sender's destination address and port, host and network firewalls,
  NAT forwarding, and the listener's address family.
- **Packets arrive but `accepted` frames stay at zero:** traffic is denied by
  `allow_from`, or the UDPSEC packets are handshake, control, or
  unauthenticated traffic rather than accepted NMEA. Raw packet counts
  include traffic that never becomes a frame.
- **Frames are accepted but nothing is extracted:** only `!<talker>VDM` and
  `!<talker>VDO` sentences ending in a `*HH` checksum-shaped suffix are
  accepted, for talkers `AI`, `AB`, `AD`, `AN`, `AR`, `AS`, `AT`, `AX`, and
  `BS`. Everything else is ignored silently.

## No output traffic

- **Routing mode:** a source that matches no route produces no output. Check
  `aismixerctl status` for the active generation and routes, and confirm that
  zones use the real source identities (`udp:<input-id>`, `udp:<alias>`,
  `udp:<remote-ip>`, or `udpsec:<station_id>`). Disable routing with
  `aismixerctl disable` to compare against legacy fan-out.
- **Deduplication:** an identical sentence is forwarded once per scope within
  30 seconds. A test that repeats one fixed sentence sees only the first copy.
- **Stale UDPSEC frames:** a UDPSEC frame that waited more than 20 seconds
  between admission and processing is refused before assembly without a log
  line; it shows only as a processor call without output. Plain UDP input is
  not affected.
- **Egress failures:** `egress_failed` above zero or failed dispatches in
  `aismixerctl show statistics outputs` point to an unreachable local route, a
  `source_ip` that is not local, or an address-family mismatch.
- **Delivery:** a completed local dispatch only means the UDP send returned.
  It is not proof that the remote consumer received the datagram.

## Serial input problems

- Confirm the device exists: `ls -l /dev/ttyUSB* /dev/ttyACM* /dev/serial/by-id/`.
- Prefer a stable `/dev/serial/by-id/...` path on Debian-family hosts;
  `ttyUSB0` and `ttyACM0` numbering can change between boots or when devices
  are added. OpenWrt does not guarantee `/dev/serial/by-id/`.
- The repository services run as root. A manual run as another user needs
  permission on the device, usually through the group that owns it (commonly
  `dialout` on Debian-family systems).
- On OpenWrt, install the kernel driver for the receiver's chipset (for
  example `kmod-usb-acm` for CDC ACM devices).
- Check the receiver's baud rate; 38400 8N1 is common, but the receiver's own
  configuration is authoritative.
- The 256-line serial queue drops the oldest line when full; serial input is
  not lossless.

A bounded raw read with pySerial is shown in
[OpenWrt Deployment: raw serial verification](OpenWrt-Deployment#optional-raw-serial-verification).

## UDPSEC session establishment

| What you see | Likely cause | Action |
| --- | --- | --- |
| Station: `⚠️ No response from server during handshake.` and mixer logs nothing | Packets do not reach the secure listener | Check `output.host` and `output.port` against the mixer's `sec_inputs` listener, firewalls and NAT in both directions, address family, and `sec_inputs[].allow_from` (denied packets are dropped silently) |
| Station: no response; mixer: `[!] Rejected <station>: unknown client` | `station_id` not authorized | Add the station's public value under the exact `station_id` in `authorized_keys.yaml`, then restart `aismixer` |
| Station: no response; mixer: `[!] Handshake error from <address>: ValueError: ClientHello identity signature verification failed` | The authorized public key does not match the station's private key | Re-read the station public value with the key tool and update `authorized_keys.yaml` |
| Station: no response; mixer: `[!] Rejected <station>: timestamp out of window` | Clocks differ by more than 30 seconds | Synchronize both clocks with NTP; boards without a real-time clock need time sync before the proxy starts |
| Station: no response; mixer: `[!] Handshake error ... invalid ClientHello packet format` or `... unsupported UDPSEC protocol version` | The endpoints are on different release lines | Put both ends on the same release line ([matrix](Release-and-Compatibility#udpsec-compatibility-matrix)) |
| Station: `❌ Server signature verification failed.` | `remote_public_key` is not the intended mixer's key, or the output points at a different mixer | Install the correct mixer public key; never bypass verification |
| Station: `⚠️ No session confirmation from server.` | The confirmation exchange was lost or rejected, or one end runs a development build from before v0.3.0 whose DATA framing predates key-epoch refresh | Retried after `reconnect_delay`; if persistent, check return-path filtering and both logs, and make sure neither end runs such a build |
| Mixer: `[!] Rejected <station>: handshake replay` | The same signed ClientHello arrived twice | Usually a duplicated datagram; repeated occurrences deserve investigation |

A successful establishment shows `[+] Confirmed secure session for <station> @ <address>`
on the mixer and `Mutual ECDHE session confirmed.` on the station.

## Liveness and migration

| What you see | Meaning | Action |
| --- | --- | --- |
| `Secure session liveness suspect: keepalive ping #N ...` followed by `... liveness recovered ...` | A ping or pong was lost and recovered in the same session (Class A) | None; occasional events are normal on mobile links |
| `liveness suspect` without `recovered`, then `Secure session liveness unresolved; starting authenticated re-handshake.` | No authenticated answer for `peer_timeout` | Check return-path firewall and NAT state and mixer reachability; a mixer crash, or a restart whose close was lost, also causes this, and the fresh handshake is the correct recovery |
| `Secure ... failed transiently (...); keeping the session ...` / "Network is unreachable" | The local interface or route is missing, for example during a Wi-Fi or cellular switch | Short episodes keep the session. A persistent one ends at `peer_timeout`, after which `Handshake send error` repeats every `reconnect_delay` until the network returns |
| Mixer: `[!] Secure listener recv contained ...` | An ICMP-derived reset or refusal surfaced on receive | Logged and ignored; it is not evidence about any session |
| Mixer: `[+] Path candidate OPENED ...` then `[+] Path migration COMMITTED ... old=... new=...`; station: `Secure session path migration acknowledged by peer.` | A completed authenticated migration (Class B) | None |
| Mixer: `[+] Path challenge RETRY n/4` | A challenge or response for the new address was lost | None while it ends in `COMMITTED` |
| Mixer: `[+] Path candidate OPENED` then `[+] Path candidate EXPIRED` without `COMMITTED` | Challenges or responses for the new address never completed | Check that return traffic reaches the station's new public address (stateful firewalls, CGNAT filtering). Later traffic opens a new candidate; otherwise the station ends at `peer_timeout` and re-establishes |
| `observed` changed with the same `session` label and a higher `path_gen` | Completed migration | None |
| `observed` changed with a new `session` label and `path_gen=0` | A fresh handshake happened | Look for the preceding `liveness unresolved`, close, or restart |
| Mixer: `[!] Secure session nonce capacity exhausted for <address>` | The current key epoch admitted its maximum of 100,000 station packets | The session ends and the station re-establishes after `peer_timeout`. For high-volume stations, set `session_refresh_interval` so each epoch is renewed well before that count |
| Station: `Secure peer closed the current session gracefully.` | The mixer shut down normally | The station reconnects after `reconnect_delay` |

A wrong or stale migration proof — a response from another address, with the
wrong token, for an older candidate, or under an old key epoch — never moves the
active path; the session continues on its current path.

The arithmetic for the replay-ledger note: every NMEA sentence and keepalive is
one DATA packet, so at a steady 20 sentences per second a single epoch reaches
100,000 packets after roughly 83 minutes. With `session_refresh_interval: 0`
(the default) a session has only one epoch.

## Local control and statistics

- **`aismixerctl` cannot connect:** local control is disabled (the default on
  Debian-family installs), `socket_path` differs from the client's default
  `/run/aismixer/control.sock` (use `--socket`), the caller lacks permission on
  the socket (root-owned `0660` by default), or the service is not running.
  The control socket requires POSIX Unix-domain sockets.
- **Every command reports `Unsupported routing control response version.`**
  (exit status 5 for a one-shot command): `aismixerctl` and the running
  `aismixer` use different control-protocol versions (v0.3.0 uses `2`, v0.2.1
  `1`). Use the `aismixerctl` from the same release, and restart `aismixer`
  after an upgrade or rollback; OpenWrt package hooks may leave the old process
  running.
- **`stale_generation` on `replace` or `disable`:** another writer changed
  routing. Read `aismixerctl status` again and retry deliberately with the
  current generation; the CLI never retries by itself.
- **A statistics filter returns nothing:** input filters match the exact
  `SELECTOR` column (for example `udp-ingress:0`), not the human-readable
  `INPUT` label; output filters match an exact target name such as
  `udp:aishub` or the displayed numeric target ID.
- **Counters reset:** statistics are process-local and start from zero after
  every restart.

## OpenWrt packages

| Symptom | Check |
| --- | --- |
| `apk` cannot find packages or reports architecture conflicts | Use the feed architecture shown in `/etc/apk/repositories.d/distfeeds.list` (for example `mips_24kc`), not `apk --print-arch`; AISMixer feeds are published only for `x86_64` and `mips_24kc` |
| Signature or trust errors | Install the repository key in `/etc/apk/keys/` and compare its SHA-256 with the value on [OpenWrt Deployment](OpenWrt-Deployment); never use `--allow-untrusted`. A package file given to `apk add` by path, as in a rollback, is trusted only through its own signature: `UNTRUSTED signature` means it is unsigned or not signed by a trusted key; use only files that `apk verify` reports as `OK` |
| Installation fails for lack of space | Check `df -h /`; Python and its dependencies need far more space than a minimal image; consider extroot |
| `aismixer` started during `apk add` | Expected: package hooks enable and start services, and the seeded listeners are broad and have no `allow_from`, so apply firewall rules or isolation before `apk add`. Stop it, configure, provision UDPSEC trust, then start |
| `Configuration preflight failed; service not started: ...` and `Skipping singleton relation after failed preflight: ...` | The `nmea_sproxy` relation's configuration or UDPSEC identity and trust is incomplete; fix it and run `/etc/init.d/nmea_sproxy restart` |
| `No nmea_sproxy relations started; all N configured relations were invalid` | Every configured relation failed preflight |
| A named relation does not appear | The file must be a regular `/etc/nmea_sproxy/instances/<name>.yaml` with a name matching `[A-Za-z0-9][A-Za-z0-9_.-]*`, must not be `instance1` while the singleton runs, and needs an init-service restart after being added |
| No `/dev/ttyACM*` or `/dev/ttyUSB*` | The USB-serial kernel driver is missing; install the matching `kmod` package |
| Commands take seconds to start | Normal Python import latency on small targets; it is not per-packet cost |
| After an upgrade or rollback, a stopped service is running, or a running one still behaves like the old revision | Expected: upgrade and rollback hooks keep the boot enable state and only run `start`, and procd restarts a running instance only if its command or a watched configuration file changed. After checking configuration, ports, and keys, run `/etc/init.d/aismixer restart` or `/etc/init.d/nmea_sproxy restart` for each service that should run, and the matching `stop` for each that should stay stopped |
| UDPSEC never establishes after an upgrade or rollback, or with a peer installed from source | Both ends must be on the same release line: `0.2.1-r4` (v0.2.1) does not interoperate with `0.3.0-r1` or a v0.3.0 source install, so upgrade or roll back the mixer and its stations together. Matching versions alone are not enough: every station's UDPSEC destination port must equal the mixer's `sec_inputs` `listen_port`. Never-edited configuration files may have been replaced by the incoming defaults (17779 in `0.3.0-r1`; 19999 on the mixer and 17777 on stations in `0.2.1-r4`), edited ones keep their ports with the new default saved beside them as `.apk-new`, and a legacy-form station configuration without `remote_port` follows the built-in default (17779 in v0.3.0, 19999 in v0.2.1). See [Release and Compatibility](Release-and-Compatibility) |

More detail: [OpenWrt Deployment](OpenWrt-Deployment).

## Further reading

- [Mobile Session Continuity](Mobile-Session-Continuity)
- [UDPSECv2 Secure Transport](UDPSECv2)
- [Installation and Operations](Installation-and-Operations)
- [Runtime Observability](Runtime-Observability)
- [`nmea_sproxy` operator guide](https://github.com/iliyan85/aismixer/blob/main/nmea_sproxy/README.md) (its Troubleshooting and Logs and diagnostics sections)
- [Behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md) for exact
  processing, routing, and UDPSEC semantics
