# Secure UDP and nmea_sproxy

UDPSEC is AISMixer's authenticated encrypted UDP transport for
station-to-mixer traffic. It is an AISMixer project protocol, not an external
standard.

`nmea_sproxy` is the station-side endpoint and initiates the exchange. The
`aismixer` secure ingress listener is the server-side endpoint. They use
authenticated ephemeral P-256 ECDHE, directional AES-256-GCM traffic keys, and
an encrypted pending-to-active confirmation. Both endpoints must be updated
together.

## Roles and relation model

One `nmea_sproxy` process represents exactly one relation:

```text
one local input (UDP or serial) -> one network output (UDPSEC or UDP)
```

On conventional Linux, run separate processes or systemd template instances
for separate local inputs or destinations. The current OpenWrt packages
instead provide one singleton procd service; see
[OpenWrt Deployment](OpenWrt-Deployment). A process does not combine inputs or
fan out to several outputs.

`nmea_sproxy` scans supported local input for literal `!AIVDM` and `!AIVDO`
sentences and forwards each extracted sentence separately. It forwards the NMEA
sentence text beginning with `!`; a preceding TAG block and other surrounding
input text are not preserved. The proxy does not construct output TAG metadata.
The `aismixer` service owns later multipart assembly, deduplication, TAG output,
routing, and fan-out.

Current local input modes are:

- UDP input through the backward-compatible top-level `listen_ip` and
  `listen_port` form;
- physical serial input, including USB virtual serial devices exposed by the
  operating system, with `input.type: serial`.

Current output modes are:

- UDPSEC output, using legacy `remote_host` and `remote_port` or explicit
  `output.type: udpsec`;
- explicitly configured plain UDP output with `output.type: udp` for a trusted
  LAN, VPN, or equivalent external security boundary.

Plain UDP is a separate, explicit relation mode. It has no UDPSEC
authentication, confidentiality, integrity, replay protection, or liveness
exchange.

Anything accepted from the local UDP listener or serial device is represented
under the configured proxy `station_id` in UDPSEC mode. Local receiver access
and `allow_from` filtering are therefore inside the station-side trust
boundary; they do not establish another cryptographic identity.

## Identity and trust

The existing operator-managed P-256 identity keys and out-of-band trust model
remain in place:

- the station signs with its long-term P-256 identity private key;
- the `aismixer` secure listener verifies that signature with the public key
  configured for the matching `station_id` in `authorized_keys.yaml`;
- the `aismixer` secure listener signs with its long-term P-256 identity private
  key;
- the station verifies that signature with its configured trusted `aismixer`
  server public key.

These long-term private keys authenticate the exchange only. They are not ECDHE
inputs and do not derive the shared secret. Trust material is not fetched,
exchanged, or enrolled automatically.

## Authenticated ephemeral key establishment

Every handshake creates a fresh in-memory P-256 ephemeral keypair at each
endpoint. The client and server validate the peer's ephemeral public point and
perform ECDHE to obtain a raw 32-byte shared secret. The ephemeral private keys
and raw shared secret are not retained in pending or active session state after
key derivation.

The byte string `b"AISMIXER-UDPSEC-ECDHE"` is a cryptographic
domain-separation label. It is not a negotiation marker. The handshake frames
contain no release selector or algorithm-negotiation field.

### Canonical authenticated transcripts

Client and server ECDSA signatures cover SHA-256 digests of canonical,
role-separated transcripts. Every logical transcript field is encoded as a
four-byte unsigned big-endian length followed by its bytes. The timestamp is
first encoded as exactly eight unsigned big-endian bytes and then framed like
the other fields.

The logical transcript roles are:

| Digest | Framed fields after the domain and role label |
| --- | --- |
| Client authentication | UTF-8 station ID, timestamp, client random, client ephemeral public key |
| Server authentication | All client fields, client signature, server random, server ephemeral public key |
| Session transcript | All client fields and signature, all server fields and signature |

The role labels separate client authentication, server authentication, and
final session-key derivation. The server signature therefore binds the complete
ClientHello, including the client identity signature, as well as the server
random and ephemeral public key. The session transcript binds both identities
and both ephemeral contributions.

ECDSA uses the long-term P-256 identity keys. Verification accepts only strict,
canonical low-S ASN.1 DER signatures with valid P-256 scalars. Ephemeral public
keys must be valid canonical 33-byte compressed SEC1 P-256 points, beginning
with `0x02` or `0x03`, and must round-trip to the same encoding. Malformed,
non-canonical, off-curve, wrong-curve, invalid-signature, and high-S inputs are
rejected.

### Handshake datagrams

The exact high-level ClientHello form is:

```text
NMEA-H|station_id|timestamp|base64(client_random)|base64(client_eph_pub)|base64(client_sig)
```

The exact high-level ServerHello form is:

```text
OK|base64(server_random)|base64(server_eph_pub)|base64(server_sig)
```

Each displayed frame is one UDP datagram with literal `|` delimiters, no
trailing delimiter, and no appended line terminator. The station ID is
non-empty UTF-8 without `|`; the transmitted timestamp is canonical unsigned
ASCII decimal; each random is 32 bytes; and each ephemeral public key is a
33-byte compressed P-256 point. Binary fields use canonical standard base64.
No extra handshake field is negotiated.

The `aismixer` secure listener checks the ClientHello timestamp against a
30-second inclusive wall-clock freshness window, authorizes the station ID,
verifies the client identity signature, validates the ephemeral point, and
admits the handshake replay record before creating the server response.

### Directional key derivation

Both endpoints hash the final authenticated session transcript and use
HKDF-SHA256 with:

- the raw P-256 ECDHE shared secret as input keying material;
- the authenticated session transcript hash as salt;
- role-separated HKDF information for client-to-server (`C2S`) and
  server-to-client (`S2C`) traffic.

The result is two independent 32-byte keys:

| Direction | Key owner and traffic |
| --- | --- |
| C2S | `nmea_sproxy` encrypts; the `aismixer` secure listener decrypts NMEA, ordinary ping, and sequence-zero confirmation ping traffic |
| S2C | The `aismixer` secure listener encrypts; `nmea_sproxy` decrypts ordinary pong and sequence-zero confirmation pong traffic |

AES-256-GCM provides authenticated encryption. There is no bidirectional
generic traffic key.

## Encrypted DATA datagrams

After key derivation, encrypted data and control messages use this binary
layout:

```text
NMEA-D || nonce[12] || ciphertext || GCM-tag[16]
```

`NMEA-D` is the literal packet prefix, with no delimiter before the binary
nonce. The nonce is a fresh random 12-byte value. AES-GCM returns the encrypted
compact JSON followed by its 16-byte authentication tag. The exact additional
authenticated data is the byte string `b"NMEA"`.

C2S JSON message types are:

- `{"type":"nmea", ...}` for an AIS NMEA sentence;
- `{"type":"ping", ...}` for confirmation and active liveness.

S2C control traffic uses `{"type":"pong", ...}`. Confirmation and ordinary
keepalive traffic use the same encrypted DATA framing and their proper
directional key; no keepalive is plaintext.

## Pending confirmation and promotion

The complete session-establishment transition is:

```text
authenticated ClientHello
    -> pending session
    -> encrypted C2S sequence-zero ping
    -> authenticated promotion
    -> encrypted S2C sequence-zero pong
    -> client-established session
```

Receiving and authenticating ServerHello alone does not establish the client
session.

The detailed lifecycle is:

1. The `aismixer` secure listener authenticates the ClientHello, derives fresh
   directional keys, installs them in a pending session keyed by the complete
   observed UDP peer socket address, and sends ServerHello.
2. ServerHello does not replace an active session. Installing a candidate at
   an address with an active session leaves that active session and its nonce
   state intact. A newer candidate at the same address replaces only the older
   pending entry.
3. `nmea_sproxy` validates ServerHello, derives the same directional keys, and
   sends an encrypted C2S confirmation ping using reserved sequence `0`.
4. The `aismixer` secure listener must decrypt that DATA packet under the
   pending C2S key. Its JSON must be a dictionary with type exactly `"ping"`,
   sequence exactly the built-in integer `0` rather than a boolean or numeric
   look-alike, an integer timestamp rather than a boolean, and `source_id`
   exactly equal to the authenticated station ID.
   The confirmation timestamp is type-checked; it is not a freshness signal.
5. The `aismixer` secure listener admits the confirmation packet's nonce to the
   pending session before promotion. It then promotes the pending session in
   one state-model transition, replacing any active session at that same
   address.
6. Promotion transfers the authenticated station identity, both directional
   AES-GCM owners, and the pending session's nonce set into the new active
   session. The admitted confirmation nonce is therefore not forgotten.
7. The `aismixer` secure listener sends an encrypted S2C pong with sequence `0`
   under the promoted S2C key.
8. The client establishes its local session only after authenticating that
   pong under the newly derived S2C key with the expected station identity and
   exact sequence.

The server emits a timestamp in the confirmation pong, but the client
completion predicate is successful authentication under the newly derived S2C
key plus the expected remote IP and port, message type, station identity, and
exact sequence; it does not validate that timestamp.

Until promotion, a same-address active session remains usable with its existing
keys. Pending failure, client timeout, pending expiry, same-address pending
replacement, or pending-capacity eviction does not remove or alter it.
Promotion is the point at which the candidate replaces it.

Sequence `0` is reserved for establishment. Ordinary active-session ping
sequences are exact built-in integers strictly greater than zero.

### Client confirmation wait

After sending the sequence-zero ping, the client waits until the fixed
confirmation deadline established for that attempt:

- an authenticated sequence-zero pong from the configured remote IP and port
  succeeds;
- a `NOSESSION` hint from that configured remote IP and port ends the attempt
  immediately;
- a datagram from another address, or malformed, undecryptable, stale-key,
  wrong-sequence, wrong-source, and otherwise unrelated traffic from the same
  address, is ignored;
- ignored traffic neither authenticates the candidate nor resets or extends
  the original deadline.

Only a valid sequence-zero pong under the newly derived S2C key can complete
the handshake. Ignored traffic can still consume processing until the fixed
deadline, but cannot extend it.

UDP loss can remove the final pong after the server has promoted the pending
session. The client then times out while the server holds the new active
session. A fresh handshake attempt is the recovery path: its pending state
again leaves the active state intact until the retry is confirmed and
promoted. Loss and ignored traffic do not extend the failed attempt's
deadline.

## Bounded server state

One `SecureState` owner contains handshake replay records, pending sessions,
active sessions, and a private nonce set owned by each pending or active
session. The production defaults are:

| State | Identity | TTL | Capacity | Expiry and capacity order |
| --- | --- | ---: | ---: | --- |
| Handshake replay | `build_handshake_replay_key(client_auth_digest, client_signature)` | 60 seconds | 100,000 records | Ordered expiry; oldest live record evicted when full |
| Pending session | Complete UDP peer socket address | 30 seconds from creation | 100,000 sessions | Creation order; oldest live pending session evicted when full |
| Active session | Complete UDP peer socket address | 300 seconds since last valid activity | 100,000 sessions | Least recently seen live session evicted when full |
| Data nonce | Exact 12 bytes within its owning pending or active session | 300 seconds | 100,000 per session | Ordered expiry; oldest live nonce evicted when full |

The peer network address is deliberately not part of handshake replay
identity. Replay identity is built from the authenticated ClientHello digest
and the exact verified client signature. Replay admission follows freshness,
station authorization, signature verification, and ephemeral-point validation;
a later server-side failure does not remove an admitted replay key.

Pending and active session identity is the complete peer socket address, not
only a station ID or IP address. A source-port change, NAT rebinding, network
change, or other address-tuple change therefore requires a new handshake.
Session migration is not implemented.

Monotonic time owns every local TTL and capacity order. State is live while
`age < ttl` and expired when `age >= ttl`. Duplicate replay keys and duplicate
nonces do not refresh expiry. Pending traffic does not extend pending lifetime.
Only promotion or a fully validated active NMEA or ordinary ping packet updates
active recency.

Nonce identity is local to its owning pending or active session, so identical
12-byte values in different owners are independent. A retained duplicate is
rejected before decryption under that owner. A new nonce is admitted only after
decryption and complete message validation, and before promotion, active-session
touch, pong generation, or NMEA action as applicable.

Expiry removes deterministic ordered prefixes; capacity eviction is
deterministic. Allowed traffic drives cleanup, so expired entries may remain
physically stored until later allowed traffic, but a directly addressed
expired session is never accepted as live. Replacing, expiring, or evicting a
session discards its private nonce state. Promotion is the exception: it
transfers the pending nonce owner intact.

During promotion, expired active entries are removed before active capacity is
considered. A same-address promotion replaces that active entry without
evicting an unrelated session; promotion at a new address evicts the
least-recently-active live entry only when the active store remains full.

All replay, pending, active, and nonce state is in memory, process-local,
non-durable, and not shared between `aismixer` processes. Restarting the
`aismixer` service loses it. A client confirmation failure or timeout does not
itself delete the server's pending entry; that entry remains subject to its
fixed TTL, same-address replacement, and capacity eviction. None of those
pending-only outcomes disturbs a same-address active session.

For the complete normative state contract and counters, see
[UDPSEC Security and State](Security-Model) and the
[Behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md).

## Established-session liveness and recovery

The station-side defaults are:

| Setting | Default | Effect |
| --- | ---: | --- |
| `keepalive_interval` | 30 seconds | Send an authenticated encrypted ping |
| `peer_timeout` | 90 seconds | End the local session when matching authenticated pongs stop arriving |
| `session_refresh_interval` | `0` | Disable planned periodic re-handshake |
| `reconnect_delay` | 5 seconds | Wait after handshake, socket, peer-timeout, or `NOSESSION` failure |

A planned refresh, when configured, starts a new handshake immediately.
Encrypted ping/pong traffic can help preserve a NAT mapping, but neither it nor
the server's separate 300-second inactivity TTL makes UDP reliable.

`NOSESSION` and `NOSESSION|station_id` are unauthenticated reconnect hints.
`nmea_sproxy` accepts such a hint only from its configured remote address and
port. During an established session it ends local state and retries after
`reconnect_delay`; during confirmation it ends the attempt immediately. A hint
is not evidence of server identity.

The proxy resolves and pins its selected remote address and port for the
process lifetime. Handshake responses, pongs, and `NOSESSION` hints from other
network endpoints are ignored.

## Post-transport ingress boundary

After an active UDPSEC session authenticates and decrypts a valid NMEA message,
its payload text becomes an immutable `IngressFrame` at the same processing
boundary used by the other producers. Secure text is converted with built-in
`str.encode(..., errors="surrogatepass")`, and the frame records
`PayloadTextMode.UTF8_SURROGATEPASS` provenance.

An NMEA message with the required `payload` key whose value is not a string
does not produce a frame or queue item. Its accepted nonce and active-session
activity remain recorded, and later valid packets continue normally. These
representation details do not alter handshake, cryptographic, replay, or
session-lifecycle rules.

See
[Data Representation, Processor, and Runtime Boundary](Data-Representation-and-Processing-Boundary)
for the shared post-ingress pipeline.

## Configuration resolution

`nmea_sproxy` selects configuration in this order:

1. `--config PATH`;
2. `NMEA_SPROXY_CONFIG`;
3. `/etc/nmea_sproxy/config.yaml`;
4. `config.yaml` next to `nmea_sproxy.py`;
5. built-in defaults.

An explicitly selected `--config` or `NMEA_SPROXY_CONFIG` path must exist.
Relative `station_private_key`, `remote_public_key`, and legacy
`aismixer_public_key` paths are resolved relative to the selected config file.

The handshake cutover adds no operator toggle, selector, certificate setting,
or replacement key format. Ordinary relation configuration remains as
documented.

## Key paths and trust setup

Standard installed station key paths are:

```text
/etc/nmea_sproxy/keys/station_private.pem
/etc/nmea_sproxy/keys/station_public.pem
/etc/nmea_sproxy/keys/aismixer_public.pem
```

`station_private.pem` stays on the station. The `aismixer` service stores
authorized station public keys, normally in
`/etc/aismixer/authorized_keys.yaml`. The station stores the trusted `aismixer`
server public key so it can verify ServerHello.

The station public-key value must be added under the matching `station_id` in
the `aismixer` service's `authorized_keys.yaml`, and the trusted `aismixer`
server public key must be copied to the station. Valid existing P-256
identity-key files and trust
configuration remain compatible with the authenticated ephemeral exchange.
Private and trusted public key files remain PEM; an authorized station
`pubkey` remains canonical standard base64 of a 33-byte compressed P-256 public
point.

Plain UDP output does not load or require the UDPSEC station private key or
`aismixer` server public key.

## Local input examples

Backward-compatible top-level UDP input:

```yaml
listen_ip: "::"
listen_port: 50000
allow_from:
  - 192.0.2.15
```

Serial input:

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

That persistent alias is a conventional-Linux example. OpenWrt does not
guarantee `/dev/serial/by-id/...`; use the serial device actually exposed on
the system and see [OpenWrt serial-device names](OpenWrt-Deployment#serial-device-names).

Windows serial port strings such as `COM4` are also accepted in manual mode.
The proxy serial reader uses its own bounded thread-to-async queue. If that
queue fills, it drops the oldest queued line so fresher real-time input can
continue. This is separate from the `aismixer` service's wait-based
runtime-stage queue policy.

## Output examples

Legacy UDPSEC output:

```yaml
remote_host: mixer.example.net
remote_port: 19999
source_ip: 192.0.2.20
```

Explicit UDPSEC output:

```yaml
output:
  type: udpsec
  host: mixer.example.net
  port: 19999
  source_ip: 192.0.2.20
```

Explicit plain UDP output:

```yaml
output:
  type: udp
  host: 192.168.10.20
  port: 17777
  source_ip: 192.168.10.15
```

## Atomic cutover and deployment

The authenticated ephemeral handshake was an atomic protocol cutover. The
v0.2.0 UDPSEC wire handshake is intentionally incompatible with v0.1.0. There
is no fallback, old/current coexistence mode, negotiation switch, certificate
system, or algorithm negotiation. Update `aismixer` and every affected
`nmea_sproxy` endpoint before expecting secure traffic to resume; a rolling
deployment with unmatched versions cannot maintain UDPSEC interoperability.

The identity-key files, out-of-band trust configuration, relation settings,
secure listener settings, and ordinary liveness settings remain usable.
Normal lifecycle operations for `aismixer` and `nmea_sproxy` preserve operator
configuration and keys. No automatic downgrade occurs.

The remainder of this deployment subsection describes the conventional-Linux
systemd installation. For the APK layout and singleton procd service, see
[OpenWrt Deployment](OpenWrt-Deployment).

The `nmea_sproxy` installer and updater deploy the shared
`core/network_policy.py`, `core/udpsec_crypto.py`, and
`core/udpsec_protocol.py` modules into `/opt/nmea_sproxy/core/` together with
the proxy runtime. This shared installed layout is required; do not copy only
`nmea_sproxy.py`.

Installed singleton layout:

```text
/etc/nmea_sproxy/config.yaml
/etc/systemd/system/nmea_sproxy.service
```

Template instance configs use:

```text
/etc/nmea_sproxy/instances/<operator-name>.yaml
/etc/systemd/system/nmea_sproxy@.service
```

The installer creates the config, instance, key, runtime, and unit layout,
preserves existing configs and keys, enables only the singleton service, and
starts no service automatically.

The proxy update script refreshes runtime, shared network-policy and
protocol/crypto modules, and unit files, then reloads systemd. It does not
modify `/etc/nmea_sproxy` configs or keys and does not restart singleton,
template, or manually run proxy processes automatically. Restart every
affected proxy only after both sides are deployed.

The uninstall script preserves `/etc/nmea_sproxy` by default. Use
`--purge-config` only when operator configs and keys should also be removed.

The current singleton and template units do not set `User=`, `Group=`, or
`DynamicUser=`. As system services they therefore run with systemd's default
root identity. A future dedicated account would also need read access to the
private key and, for serial input, permission to open the configured device.

## Security scope and limits

The ephemeral exchange provides forward secrecy with important qualifications:
later compromise of a long-term identity key does not by itself reconstruct
completed session keys once the corresponding old ephemeral private keys and
raw shared secrets are gone.

This property does not protect a compromised endpoint or session secrets read
from endpoint memory. It does not protect future handshakes while an identity
private key is actively compromised, because that key can authenticate an
impersonator. This is an implemented property supported by engineering
validation, not formal cryptographic verification.

UDPSEC also does not provide:

- proof that an AIS payload is semantically true or physically accurate;
- AIS spoofing detection or anomaly detection;
- guaranteed UDP delivery, ordering, or retransmission;
- complete denial-of-service resistance;
- confidentiality for IP addresses, packet timing, packet lengths, or the
  cleartext ClientHello station ID;
- authenticated `NOSESSION` hints;
- certificates, PKI enrollment or revocation, or algorithm agility.

## nmea_sproxy non-goals

`nmea_sproxy` does not:

- combine several local inputs in one process;
- fan out one relation to multiple destinations;
- assemble multipart AIS;
- deduplicate logical messages;
- select `aismixer` routes;
- preserve incoming TAG blocks;
- construct or rewrite `aismixer` output TAG metadata;
- provide storage, analytics, or reliable delivery.

The `aismixer` service performs assembly, deduplication, TAG output, and routing
after ingress.

## Further documentation

- [UDPSEC Security and State](Security-Model)
- [Network Endpoint Controls](Network-Endpoint-Controls)
- [Installation and Operations](Installation-and-Operations)
- [OpenWrt Deployment](OpenWrt-Deployment)
- [AISMixer security policy](https://github.com/iliyan85/aismixer/blob/main/SECURITY.md)
- [Behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md)
- [Full `nmea_sproxy` operator guide](https://github.com/iliyan85/aismixer/blob/main/nmea_sproxy/README.md)
- [Retained legacy page URL](UDPSEC-and-nmea_sproxy)
