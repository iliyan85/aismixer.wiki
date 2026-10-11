# Security Model

This page states what AISMixer protects, what it deliberately does not, and how
its controls layer with the operator's own network and host security. The
transport protocol is described in [UDPSECv2 Secure Transport](UDPSECv2). To
report a vulnerability, follow the
[security policy](https://github.com/iliyan85/aismixer/blob/main/SECURITY.md);
do not use public issues or discussions.

UDPSEC statements below describe v0.3.0, which the OpenWrt `0.3.0-r1` packages
ship. The v0.2.1 line, including the `0.2.1-r4` packages, shares the same
identity model and cryptographic primitives but not session continuity, and
its UDPSEC wire format does not interoperate with v0.3.0 (see
[Release and Compatibility](Release-and-Compatibility)).

## Trust boundaries at a glance

| Hop or surface | Protection | What remains the operator's job |
| --- | --- | --- |
| Station `nmea_sproxy` -> `aismixer` over UDPSEC | Mutual endpoint authentication, encryption, integrity, replay protection, authenticated liveness and path migration | Key custody, firewalling, availability |
| Station -> `aismixer` over plain UDP | None cryptographic | Network isolation (LAN, VPN), `allow_from`, firewall |
| Local receiver -> `nmea_sproxy` | None cryptographic; optional `allow_from` on UDP input | Physical and local network access to the station |
| `aismixer` -> UDP destinations | None; egress is plain UDP | Network path to consumers |
| Operator -> `aismixer` local control | Unix socket file ownership, group, and mode | Account and group management on the host |
| AISMixer APK feed -> OpenWrt host | Signed repository index under a trusted repository key; a package file given to `apk add` by path, as in a rollback, is trusted only through its own package signature | Installing the right key; using only package files that `apk verify` reports as `OK`; never `--allow-untrusted` |

## What UDPSEC protects

- **Endpoint authentication in both directions.** The mixer accepts only
  stations whose public keys it has authorized by name; the station accepts
  only the one mixer key it trusts. Both prove possession of their long-term
  P-256 keys by signing the handshake transcript.
- **Confidentiality and integrity** of NMEA payloads and all in-session control
  traffic (keepalives, close, key refresh, path migration) with AES-256-GCM
  under per-direction keys.
- **Replay resistance within implemented bounds.** The mixer remembers every
  DATA nonce it admits from a station for the life of that key epoch; the
  station keeps no nonce ledger and acts on a mixer reply only once, and only
  if it matches what it is waiting for. Handshakes have their own bounded
  replay record.
- **Authenticated liveness.** Only authenticated, matching answers count as
  evidence that the peer is reachable.
- **Authenticated path migration.** A new address must authenticate under the
  session's current keys and prove return routability before it receives the
  session's replies.
- **No downgrade.** There is no plaintext reset, no plaintext `NOSESSION`, no
  version or algorithm negotiation, and no automatic fallback to plain UDP.

## What UDPSEC does not prove

UDPSEC authenticates *endpoints* and protects *transport*. It does not
establish:

- the identity of any **vessel**, the accuracy of reported **positions**, or
  the **physical radio origin** of a message;
- the **absence of AIS spoofing** — a station faithfully forwards whatever its
  receiver produced, including spoofed or erroneous reports;
- **delivery or ordering** — UDP stays lossy, and UDPSEC never buffers,
  retransmits, or replays NMEA;
- that an **endpoint is uncompromised** — anyone holding a station's private
  key is that station;
- **complete denial-of-service resistance** — bounded state limits memory, but
  does not stop floods, and UDPSEC rejection logging is not rate-limited: log
  volume follows the sender's packet rate, and a log sink that falls behind
  stalls all `aismixer` input (datagrams outside `allow_from` are dropped
  without a log line);
- **confidentiality of metadata** — peer IP addresses, packet timing, and
  packet sizes are visible on the network; and
- confidentiality of the **station identifier**, which travels in cleartext in
  the ClientHello.

There is no PKI, certificate, enrollment, or revocation protocol and no
algorithm agility. AIS spoof and anomaly detection is a research direction on
the [Roadmap](Roadmap), not a current feature.

## Identity is not an address

| Value | What it is | What it is not |
| --- | --- | --- |
| UDPSEC station identity | The authenticated `station_id` whose key verified; routing source `udpsec:<station_id>` | — |
| Source IP address and port | For UDPSEC, only the session's current path; for plain UDP, an operational label (`udp:<remote-ip>`) | Cryptographic identity |
| Plain UDP input `id` or alias | Operator labels for routing (`udp:<id>`, `udp:<alias>`) | Authentication |
| `sec_inputs[].id` | A listener label that may supply TAG `s` | A replacement for the authenticated station |
| Emitted TAG `s` | Output metadata | Routing identity or proof of origin |

A UDPSEC session is identified by its mixer-issued session locator, never by
its address. A new address gains nothing without authentication, and it
receives the session's replies only after the mixer's return-routability
proof.

UDPSEC authenticates the **proxy relation**, not the receiver behind it.
Everything a station accepts from its local UDP listener or serial device is
forwarded under that station's identity. Bind local UDP inputs narrowly (for
example to `127.0.0.1` or a dedicated interface), use `allow_from`, and protect
physical access to serial receivers.

## Keys and manual trust

| Key | Location (conventional / OpenWrt) | Rule |
| --- | --- | --- |
| Mixer private key | `/etc/aismixer/keys/aismixer_private.pem` | Never leaves the mixer |
| Mixer public key | `/etc/aismixer/keys/aismixer_public.pem` | Copied to each station as its `remote_public_key` |
| Station private key | `/etc/nmea_sproxy/keys/station_private.pem` | Never leaves the station; never copy it to the mixer |
| Station public value | Printed by the key tool | Added to the mixer's `authorized_keys.yaml` under the station's name |

- Neither the repository installers nor the OpenWrt packages ship a private
  key. Identities are generated locally; repository example keys are not
  deployment trust material.
- Private keys are written with mode `0600` and public keys with `0644`; the
  installers and OpenWrt init scripts create the key directories with `0700`.
- Trust is always explicit and manual. Move public keys through a channel you
  already trust, such as an authenticated SSH session, and verify you copied
  the intended key.
- **Revoking a station:** remove its entry from `authorized_keys.yaml` and
  restart `aismixer`. Restart discards all sessions, and the removed station
  can no longer complete a handshake.
- **Replacing the mixer key** requires installing the new public key on every
  station of that mixer.
- **Replacing a station key** changes the station's identity and requires new
  authorization. Never use the key tool's `--force` on a valid identity; to
  print an existing station's public value, use `--repair-public`.
- Identity tooling fails closed on partial, malformed, or mismatched key pairs
  instead of silently generating replacements.

The shipped systemd units and OpenWrt init scripts run the services as root.
Operators who want privilege separation must create a dedicated account and
adjust the unit themselves; that account then needs read access to its private
key and, for serial input, to the device.

## Forward secrecy

Every session handshake and every key-epoch refresh uses fresh ephemeral P-256
ECDHE keys. Once those ephemeral private keys and shared secrets are gone, a
later compromise of a long-term identity key does not by itself reveal the
traffic keys of completed sessions.

This does not protect an endpoint that is compromised while secrets are in
memory, and a currently compromised identity key allows impersonation in future
handshakes. It is an implemented property supported by engineering validation,
not by formal cryptographic verification.

## Network policy layering

- `allow_from` is available on `aismixer` `udp_inputs` and `sec_inputs` and on
  `nmea_sproxy` UDP input. It accepts literal IP addresses and CIDR networks;
  omitted means unrestricted and `[]` denies everything.
- On a secure listener, `allow_from` is checked before any cryptographic work
  or state change. Denied packets get no response.
- `allow_from` is application-level: packets still reach the process. Keep a
  host or network firewall in front of every listener.
- For **mobile stations**, `allow_from` on `sec_inputs` also limits where a
  session can migrate or re-establish. An address outside the list can neither
  prove a migration nor complete a handshake, so allow the carrier ranges
  stations may appear from, or rely on the firewall and UDPSEC authentication
  instead.
- Outbound `source_ip` binds a source address; it does not select an
  interface or routing table.
- Plain UDP belongs only inside a trusted boundary and is never a UDPSEC
  fallback.

See [Network Endpoint Controls](Network-Endpoint-Controls) for exact syntax.

## Local control socket

- The control socket is opt-in on Debian-family installations and enabled in
  the packaged OpenWrt configuration.
- Authorization is the socket file's owner, group, and mode (default `"0660"`,
  root-owned) together with its parent directory. There is no application
  token, and no remote or network control transport exists.
- The socket is created under a restrictive umask so it is never briefly more
  permissive than configured, and a live socket is never displaced at startup.
- `expected_generation` protects against stale routing writes; it is not
  authentication.

See [Runtime Routing Control](Runtime-Routing-Control).

## Logs and configuration

Diagnostic lines never contain keys, nonces, signatures, or challenge tokens.
Logs and configuration files still reveal deployment topology, station names,
and addresses; redact them before sharing, as the security policy asks.

## Secure state

All UDPSEC session, epoch, path, and replay state is in memory, bounded, local
to one process, and lost on restart. The bounds are listed in
[UDPSECv2: bounded mixer state](UDPSECv2#bounded-mixer-state), and the
comparative ownership model is in
[State, Lifecycle, and Limits](State-Lifecycle-and-Limits).

## Further reading

- [Security policy](https://github.com/iliyan85/aismixer/blob/main/SECURITY.md)
- [UDPSECv2 Secure Transport](UDPSECv2)
- [Mobile Session Continuity](Mobile-Session-Continuity)
- [Network Endpoint Controls](Network-Endpoint-Controls)
- [Operational Boundaries](Known-Limitations)
- [Behavioural contract, section 11](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md#11-secure-local-state)
