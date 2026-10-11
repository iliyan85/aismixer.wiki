# UDPSECv2 Secure Transport

UDPSEC is AISMixer's authenticated and encrypted UDP transport between a
station-side [`nmea_sproxy`](Secure-UDP-and-nmea-sproxy) and the `aismixer`
secure listener (`sec_inputs`). It is a project-specific protocol, not an
external standard. The current version is **UDPSECv2** (protocol version `2`).

> **Release status.** This page describes UDPSECv2 as released in v0.3.0,
> including its session-continuity parts (session locator, in-session key-epoch
> refresh, authenticated path migration, and liveness recovery). The OpenWrt
> 25.12 `0.3.0-r1` packages for the `x86_64` and `mips_24kc` feeds are a
> package revision of v0.3.0 and carry the same protocol. v0.2.1 and the earlier
> OpenWrt `0.2.1-r4` packages use an earlier wire format that does **not**
> interoperate with v0.3.0. Keep both ends of a relation on the same release
> line, and upgrade or roll back both ends together; see
> [Release and Compatibility](Release-and-Compatibility).

Related pages: [Mobile Session Continuity](Mobile-Session-Continuity) explains
how sessions survive packet loss and address changes, and
[Security Model](Security-Model) states what UDPSEC does and does not protect.
The canonical
[behavioural contract, section 11](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md#11-secure-local-state)
is normative for exact edge semantics.

## At a glance

| Concern | UDPSECv2 behaviour |
| --- | --- |
| Endpoint identity | Long-term P-256 ECDSA key pairs for each station and for the mixer; trust and station authorization are provisioned manually |
| Establishment | Signed ephemeral P-256 ECDHE handshake, HKDF-SHA256, independent per-direction AES-256-GCM keys, encrypted confirmation |
| Traffic protection | After confirmation, NMEA, keepalives, and every control message travel encrypted in one DATA channel |
| Session identity | A mixer-issued session locator bound to the authenticated station, never the source IP address and port |
| Key renewal | Optional in-session key-epoch refresh; not a new session |
| Replay protection | Every admitted DATA nonce is retained for the life of its key epoch |
| Liveness | Only authenticated, matching answers count; a missed answer is retried, not fatal |
| Address change | Authenticated path migration after a return-routability proof |
| Failure handling | Fail closed; recovery from a terminal failure is always a fresh authenticated handshake |
| Fallback | None: no plaintext reset, no `NOSESSION`, no downgrade, no automatic plain UDP |
| State | In memory and process-local; restarting either end needs a new session |

## Roles and trust

| Role | Process | Holds | Trusts |
| --- | --- | --- | --- |
| Client (station) | `nmea_sproxy` | `station_private.pem` | One configured mixer public key (`remote_public_key`) |
| Server (mixer) | `aismixer` secure listener | `aismixer_private.pem` | Station public keys authorized by name in `authorized_keys.yaml` |

The mixer accepts a handshake only from a `station_id` listed in
`authorized_clients`, signed by the matching station key. The station accepts
a reply only when it is signed by its configured mixer key. Trust material is
never fetched, enrolled, or exchanged automatically, and there is no PKI,
certificate, revocation, or algorithm negotiation. Long-term identity keys only
sign handshake and key-epoch refresh transcripts; they are never key-agreement
inputs.

Provisioning is described in
[`nmea_sproxy` identity and trust](Secure-UDP-and-nmea-sproxy#identity-and-trust).

## Session establishment

```text
nmea_sproxy                                         aismixer secure listener
-----------                                         ------------------------
fresh ephemeral P-256 key
ClientHello: version 2, station_id, timestamp,
  random, ephemeral key, identity signature  ---->  source policy (allow_from) first
                                                    timestamp within 30 s of mixer clock
                                                    station authorized, signature valid
                                                    handshake replay record admitted
                                                    mint session locator
                                                    fresh ephemeral key, ECDHE, HKDF
                                                    install PENDING session
                                              <---- ServerHello: version 2, locator,
                                                      random, ephemeral key, signature
verify mixer signature (waits up to 5 s)
derive the same C2S / S2C keys
encrypted ping, sequence 0                  ---->  decrypt under pending C2S key
                                                    promote PENDING -> ACTIVE session
                                              <---- encrypted pong, sequence 0
session confirmed ("Mutual ECDHE session confirmed.")
```

Key points:

- Both signatures cover canonical, length-prefixed, role-separated SHA-256
  transcript digests. The protocol version is bound into the transcript, and
  the mixer's signature also covers the complete ClientHello and the session
  locator, so neither can be substituted.
- HKDF-SHA256 derives two independent 32-byte keys: client-to-server (C2S) and
  server-to-client (S2C). There is no shared bidirectional traffic key.
- A ServerHello alone does not establish anything. The mixer holds the new
  relation as *pending* until the encrypted sequence-zero ping proves the
  station derived the same keys; the station is established only after
  authenticating the sequence-zero pong.
- A pending candidate never disturbs an existing active session on the mixer.
  If confirmation fails or times out, that older session is left intact until
  it is replaced by a confirmed handshake or expires on its own.
- A failed attempt waits `reconnect_delay` (default 5 seconds) before the next.
- Handshake timestamps must be within 30 seconds of the mixer's wall clock.
  Synchronize station clocks (NTP) before starting UDPSEC.

## Session model

An established relation is one **LogicalSession** on the mixer. It has three
separate layers:

| Layer | Contents | Changes when |
| --- | --- | --- |
| LogicalSession | Authenticated station, session locator, creation and last-activity times | Only a fresh establishment creates a new one |
| Crypto epoch | Directional AES-256-GCM keys, epoch generation, the epoch's replay ledger | An in-session key-epoch refresh commits |
| Path state | Active path (where replies go), at most one candidate path, at most one retired path, path generation | An authenticated path migration commits |

**Session identity is not the public tuple.** An active session is selected by
the receiving listener plus its 16-byte, mixer-minted **session locator**,
which every DATA packet carries. The source IP address and port are only the
session's current *path*. The locator is a lookup hint, not a credential: it is
cryptographically bound into every packet's authentication, and by itself it
cannot authenticate a packet, satisfy `allow_from`, or move a session. A packet
whose locator matches no live session is dropped silently without a reply.
(A *pending* candidate, before confirmation, is still bound to its listener and
exact peer address.)

| Event | Same session? | Locator | Key epoch | Active path |
| --- | --- | --- | --- | --- |
| Liveness recovery (lost ping or pong) | Yes | Unchanged | Unchanged | Unchanged |
| In-session key-epoch refresh | Yes | Unchanged | New generation | Unchanged |
| Authenticated path migration | Yes | Unchanged | Unchanged | New path after proof |
| Fresh establishment | **No**, new session | New | Generation 0 | Address of the new handshake |

Multipart AIS reassembly follows the LogicalSession, not the address: fragments
of one message that arrive before and after a path migration or a key refresh
still assemble together.

## Encrypted DATA channel

After confirmation, every message is an encrypted DATA packet: NMEA sentences,
keepalive pings and pongs, graceful close, key-refresh control, and
path-migration control. The binary framing is:

```text
"NMEA-D2" | session locator (16 bytes) | epoch selector (1 byte) | nonce (12 bytes) | AES-256-GCM ciphertext + tag (16 bytes)
```

The authenticated associated data binds the prefix, the session locator, and
the full 32-bit epoch generation. The one-byte epoch selector only chooses
which live epoch to try; a packet re-labelled for another epoch fails
authentication. Every send, including every retransmission, is freshly
encrypted with a new random nonce, with one exception: when the station
retransmits the `REFRESH_INIT` of a pending refresh, the mixer re-sends its
cached `REFRESH_REPLY` datagram unchanged.

Plaintext, malformed, wrong-key, wrong-locator, or otherwise unauthenticated
datagrams cannot create, confirm, extend, migrate, refresh, or close a session.

## Key-epoch refresh

With `session_refresh_interval` above zero, the station periodically renews the
traffic keys **inside the same session** through a fresh signed ECDHE exchange
carried in the encrypted channel:

```text
REFRESH_INIT   station -> mixer   under the current epoch
REFRESH_REPLY  mixer -> station   under the current epoch
REFRESH_CONFIRM station -> mixer  under the new epoch
REFRESH_ACK    mixer -> station   under the new epoch
```

- Forwarding continues under the current epoch while the new one is prepared;
  the station switches only after an authenticated `REFRESH_ACK`.
- A refresh not committed within 15 seconds is abandoned and the current epoch
  stays in use. Each phase makes at most 6 transmission attempts, at least
  2 seconds apart, each freshly encrypted.
- After a commit, the mixer accepts stragglers under the previous epoch for a
  5-second overlap. An unconfirmed server-side candidate epoch lives at most
  30 seconds.
- The new keys come from fresh ECDHE material, never from the old keys.
- A refresh keeps the session locator, active path, and forwarding loop. It is
  neither a new session nor a path change.

The default `session_refresh_interval: 0` disables planned refresh. A liveness
failure still leads to a fresh full handshake, not a refresh.

## Replay protection

- The mixer keeps a per-epoch replay ledger for the station's DATA; replay
  tracking is one-sided. Every admitted DATA nonce is retained for the epoch's
  whole usable lifetime; nonces have no independent TTL and are never evicted,
  so a replay is rejected for as long as its epoch can still decrypt it. The
  station keeps no nonce ledger: it acts on a mixer reply only when the reply
  matches what it is waiting for, and only once.
- The ledger is bounded (100,000 nonces per epoch). When the **current**
  epoch's ledger is full, the next distinct packet fails closed: the session
  is removed without any wire response, the station's pings go unanswered
  until its `peer_timeout` bound starts a fresh authenticated handshake, and
  NMEA sent meanwhile is lost. Exhausting a pending or retiring epoch
  discards only that epoch.
- Each NMEA sentence and each keepalive from the station is one DATA packet.
  Without planned refresh a session has a single epoch, so after about
  100,000 station packets it ends and is re-established. High-volume stations
  can set `session_refresh_interval` so each epoch is renewed well before
  that point.
- A nonce becomes part of the ledger only after decryption and full message
  validation, so forged or malformed traffic cannot fill it.
- Handshakes have a separate bounded replay record (60 seconds, 100,000
  records) keyed by the authenticated ClientHello digest and signature, not by
  network address.
- Replay ownership is per epoch, not per path: migrating to a new address
  never resets or duplicates a ledger.

## Liveness, migration, and close

- **Liveness.** The station sends an encrypted ping every `keepalive_interval`
  (default 30 seconds) and the mixer answers each with a pong. An unanswered
  ping is retransmitted; only `peer_timeout` (default 90 seconds) without any
  authenticated evidence ends the session.
- **Path migration.** When authenticated current-epoch traffic for a live
  session arrives from a new address, the mixer challenges that address and
  moves the session's replies there only after an authenticated response comes
  back from it.
- **Graceful close.** On a normal shutdown each end sends one encrypted,
  best-effort `close` message. A station that receives a valid close waits
  `reconnect_delay` and then establishes a new session. A crash cannot send a
  close and UDP may lose it; the liveness bound and the mixer's idle expiry
  remain the fallbacks.

Both continuity mechanisms are explained in detail in
[Mobile Session Continuity](Mobile-Session-Continuity).

## Failure handling and no fallback

UDPSEC fails closed:

- there is no plaintext reset, no plaintext `NOSESSION` message, no downgrade
  control, and no version or algorithm negotiation;
- a ClientHello or ServerHello with any protocol version other than `2` is
  rejected;
- UDPSEC never falls back to plain UDP automatically; plain UDP is a separate,
  explicitly configured output mode;
- every recovery from terminal failure is a fresh signed handshake with fresh
  ephemeral keys; and
- NMEA payloads are never buffered, retransmitted, or replayed by UDPSEC.
  Sentences sent into an outage can be lost even when the session survives.

All session, epoch, path, and replay state is in memory and local to one
process. Restarting `aismixer` or `nmea_sproxy` discards it; the station then
performs a fresh handshake.

## Bounded mixer state

These are fixed process constants, not YAML settings:

| State | Bound |
| --- | --- |
| Handshake replay records | 60 seconds; 100,000 records |
| Pending (unconfirmed) sessions | 30 seconds from creation; 100,000 |
| Active sessions | Expire after 300 seconds without valid activity; 100,000; least-recently-active evicted when full |
| DATA replay ledger | 100,000 nonces per epoch; no TTL; at most three live epochs per session (retiring, current, pending) |
| Pending refresh epoch | 30 seconds |
| Retiring epoch overlap | 5 seconds |
| Migration candidate path | One per session; fixed 10-second lifetime |
| Retired path grace | One per session; 5 seconds |
| Path challenge sends | At most 4 per candidate, at least 2 seconds apart |

Valid NMEA or ping traffic keeps an active session alive. Expired state is
removed by allowed traffic and by a periodic maintenance task on the mixer.
Bounded state limits memory use; it does not make UDPSEC resistant to every
denial-of-service condition.

## Wire summary

| Datagram | Form |
| --- | --- |
| ClientHello | `NMEA-H\|2\|station_id\|timestamp\|random\|ephemeral_key\|signature` (binary fields in canonical base64) |
| ServerHello | `OK\|2\|session_locator\|random\|ephemeral_key\|signature` |
| DATA | `NMEA-D2` + locator + epoch selector + nonce + ciphertext + tag (binary) |

The ClientHello station ID is visible in cleartext. Exact field encodings,
digests, and validation rules are in the contract and in
[`core/udpsec_protocol.py`](https://github.com/iliyan85/aismixer/blob/main/core/udpsec_protocol.py).

## Observing sessions

On the station, a `Runtime:` line roughly every 60 seconds shows the session
label (first 8 hex digits of the locator), key epoch, local liveness state, the
public address the mixer last observed, and the committed path generation:

```text
Runtime: input=serial output=udpsec forwarded=640 messages / 51.20KiB session=8fb44452 epoch=0 peer=alive observed=192.0.2.10:41000 path_gen=0 age=28s
```

A new `session` label means a fresh establishment; a raised `epoch` means a
key refresh; a raised `path_gen` with the same label means a committed
migration. These fields are observational only. See the
[`nmea_sproxy` guide](https://github.com/iliyan85/aismixer/blob/main/nmea_sproxy/README.md#-logs-and-diagnostics)
and [Troubleshooting](Troubleshooting) for log interpretation.

## Compatibility

The UDPSECv2 wire format of v0.3.0 and the OpenWrt `0.3.0-r1` packages does not
interoperate with earlier builds, including v0.2.1 and the `0.2.1-r4` OpenWrt
packages. There is no compatibility mode, and matching ports alone do not make
a mixed-version relation work. Upgrade `aismixer` and every `nmea_sproxy` of a
relation together, roll them back together too, or keep them all on the same
release line. The full matrix is on
[Release and Compatibility](Release-and-Compatibility).

## Further reading

- [Mobile Session Continuity](Mobile-Session-Continuity)
- [Security Model](Security-Model)
- [Secure UDP and `nmea_sproxy`](Secure-UDP-and-nmea-sproxy)
- [Troubleshooting](Troubleshooting)
- [Behavioural contract, section 11](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md#11-secure-local-state)
- [`nmea_sproxy` operator guide](https://github.com/iliyan85/aismixer/blob/main/nmea_sproxy/README.md)
- [Security policy](https://github.com/iliyan85/aismixer/blob/main/SECURITY.md)
