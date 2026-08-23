# UDPSEC Security and State

UDPSEC is AISMixer's authenticated encrypted UDP transport between a configured
station and the mixer. It is an AISMixer project protocol, not an external
standard.

This page explains the implemented server-side security boundary and the
process-local replay, pending-session, active-session, and private nonce state.
The [behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md#11-secure-local-state)
remains normative for exact observable semantics.

## Security Boundary

UDPSEC provides mutual key-based authentication during the handshake and
authenticated encryption for AIS data and ping/pong traffic. A station
authenticates with its configured identity key, and the station verifies the
configured `aismixer` server public key.

The boundary is deliberately narrower than AIS truth validation:

| Signal or surface | What it establishes | What it does not establish |
| --- | --- | --- |
| UDPSEC station key | Possession of an authorized station private key | Vessel identity, radio origin, or physical accuracy of AIS data |
| AES-GCM packet validation | Integrity and confidentiality for pending confirmation or active traffic | Semantic truth of the decrypted payload |
| `sec_inputs[].allow_from` | Application-level source-address filtering before cryptographic work | Cryptographic identity |
| Peer source IP and port | The socket address to which the current session is bound | A durable station identity or session-migration identity |
| Routing `source_id` | `udpsec:<authenticated-station-id>` for accepted UDPSEC data | The emitted NMEA TAG `s` value |
| Ingress or emitted TAG metadata | Metadata used by later processing | Authentication of the sender or AIS claims |

Plain UDP has no equivalent confidentiality, station authentication, integrity,
replay, or liveness guarantees. UDP aliases, listener IDs, source addresses, and
TAG fields remain operational inputs rather than cryptographic identities.

The station-side trust boundary also matters. `nmea_sproxy` forwards accepted
local UDP or serial input under the proxy's station identity. UDPSEC authenticates
that proxy relation; it does not separately authenticate the local receiver or
each local UDP sender.

## Implemented Cryptographic Profile

Every handshake generates fresh ephemeral P-256 keypairs at both endpoints and
derives an ephemeral ECDHE shared secret. Long-term P-256 identity private keys
authenticate the exchange with ECDSA; they do not participate in shared-secret
derivation. Existing identity-key files and the out-of-band trusted-public-key
model remain the operator trust anchors.

Client and server signatures cover canonical SHA-256 transcript digests whose
fields are length-prefixed and role-separated. Ephemeral public keys must be
canonical compressed P-256 points, and handshake signatures must be canonical
low-S DER. The label `b"AISMIXER-UDPSEC-ECDHE"` provides cryptographic domain
separation; it is not a negotiation field.

HKDF-SHA256 uses the ephemeral shared secret and authenticated session
transcript to derive two independent 32-byte keys:

- C2S, owned by the client for encryption and by the server for decryption;
- S2C, owned by the server for encryption and by the client for decryption.

AES-256-GCM protects encrypted data and control messages with a random 12-byte
nonce and `NMEA` as additional authenticated data. Pending and active session
state retain separate C2S and S2C AES-GCM owners. Ephemeral private keys and the
raw shared secret are not retained as pending or active session state after key
derivation.

The ClientHello timestamp is accepted when:

```text
abs(server_wall_time - transmitted_timestamp) <= 30 seconds
```

The boundary is inclusive. `NOSESSION` remains an unauthenticated reconnect
hint; the proxy acts on it only when it comes from the configured remote address
and port.

For the current wire frames, confirmation-wait behavior, compatibility cutover,
and coordinated deployment procedure, use
[Secure UDP and `nmea_sproxy`](Secure-UDP-and-nmea-sproxy).

## Clock Ownership

Wall and monotonic time have separate responsibilities:

| Clock | Current uses |
| --- | --- |
| Wall clock | Handshake timestamp freshness, pong timestamps, and timestamped diagnostics |
| Monotonic clock | Handshake replay TTL, pending creation and TTL, active creation and last activity, active TTL, data-nonce TTL, and local capacity order |

One monotonic observation is used for all local-state decisions associated with
an allowed received packet. The ingress network policy runs first. A denied
packet performs no secure-state clock read, session cleanup, state mutation, or
cryptographic work, and receives no `NOSESSION` response.

For all process-local UDPSEC TTL state:

> State is live while `age < ttl` and expires when `age >= ttl`.

Wall-clock movement cannot expire, revive, or extend replay, pending, active, or
nonce records.

## State Ownership And Limits

One `SecureState` object owns verified handshake replay records, pending
sessions, active sessions, the accepted data nonces privately owned by every
pending or active session, lifecycle ordering, and statistics. Production uses
one module-wide owner shared by secure listeners in the process. Injected owners
and clocks are test seams, not YAML settings.

| State | Identity | TTL | Capacity | Refresh or duplicate effect |
| --- | --- | ---: | ---: | --- |
| Handshake replay record | Exactly `build_handshake_replay_key(client_auth_digest, client_signature)`; peer address excluded | 60 seconds | 100,000 process-wide | Duplicate rejection does not refresh |
| Pending session | Exact complete peer socket address | 30 seconds from creation | 100,000 process-wide | Traffic does not refresh pending lifetime |
| Active session | Exact complete peer socket address | 300 seconds since last valid activity | 100,000 process-wide | Fully validated active traffic refreshes activity; invalid or replayed traffic does not |
| Accepted data nonce | Exact 12-byte nonce within one pending or active owner | 300 seconds from admission | 100,000 per pending or active session | Replay rejection does not refresh or touch an active session |

Pending and active capacities are independent. There is no smaller process-wide
nonce quota in addition to the per-owner limit; current and peak nonce
statistics aggregate retained records across pending and active state.

These are hard production defaults in the Python implementation. They are not
the optional `None` capacities used by the deduplicator and multipart assembler,
and they are not currently exposed through YAML.

## Handshake Replay Lifecycle

Replay identity is exactly:

```python
build_handshake_replay_key(client_auth_digest, client_signature)
```

`client_auth_digest` is the authenticated digest built from the parsed
ClientHello, and `client_signature` is the exact verified identity signature.
The peer network address is not part of this identity.

Admission happens in this order:

1. the packet passes the listener network policy;
2. one monotonic time is observed and expired pending and active prefixes are
   cleaned;
3. wall-clock freshness is checked;
4. the station ID is found in the authorized-key map;
5. the long-term identity signature and ephemeral public point are validated;
6. the replay key is admitted;
7. the server creates its ephemeral key material, derives directional keys,
   installs pending state, and sends ServerHello.

If a server-side step fails after replay admission, the accepted replay record
remains retained. A retry cannot erase the fact that the verified handshake was
already consumed.

Replay admission first removes the expired ordered front prefix. If capacity is
still full, it evicts exactly the oldest live record before admitting the new
one. A live duplicate is rejected without refreshing its expiry.

This is bounded replay memory. A record is no longer remembered after its
60-second TTL or a capacity eviction. Documentation must not describe it as
indefinite replay history.

## Pending Confirmation And Promotion

An authenticated ClientHello and ServerHello exchange installs a pending
session at the exact peer address. It does not establish an active session and
does not replace or touch an existing active session at that address. A newer
pending candidate at the same address replaces only the older pending entry.
Pending failure, client timeout, expiry, replacement, or capacity eviction
leaves the active entry intact.

The state transition is:

```text
authenticated ClientHello
    -> pending directional C2S/S2C owners
    -> encrypted C2S sequence-zero ping
    -> authenticated promotion
    -> encrypted S2C sequence-zero pong
    -> client-established session
```

The confirmation DATA packet must decrypt under the pending C2S owner and
decode to a strict ping:

- `type` is `"ping"`;
- `seq` is the exact built-in integer `0`, not a Boolean;
- `timestamp` is an integer, not a Boolean;
- `source_id` equals the authenticated station ID.

The server admits the confirmation nonce to the pending owner before promotion.
Promotion removes the pending entry and, in one state-model transition,
replaces any live active session at the address. The station identity, C2S and
S2C AES-GCM owners, and pending nonce state transfer to the new active session;
its creation and activity times begin at promotion. The server then encrypts
the sequence-zero pong with the promoted S2C owner.

Ordinary active pings require exact built-in integer sequences greater than
zero. Active liveness uses encrypted ping/pong only; there is no unencrypted
liveness datagram.

## Active Session Lifecycle

An active session retains the exact peer socket address, authenticated station
ID, separate directional AES-GCM owners, monotonic creation and last-seen
times, and its private nonce set.

Active sessions are ordered from least to most recently active. Promotion and
fully validated encrypted ping or NMEA activity place a session at the
most-recent end. The 300-second TTL is an inactivity TTL, not a maximum
lifetime. Malformed, mismatched, expired, replayed, or otherwise invalid
traffic does not touch the session.

### Cleanup And Capacity

After network policy accepts any packet, including a handshake or unknown
packet, the server removes the expired ordered prefixes of both pending and
active stores before packet-specific handling. Expired state can remain
physically stored until allowed traffic arrives, but an exactly expired
directly addressed entry is never treated as live.

Pending capacity evicts the oldest live pending entry. Active capacity, applied
only during promotion at a new address, evicts the least-recently-active live
active entry. Expired entries are removed before live capacity eviction, and
equal timestamps follow deterministic installation or activity order.

A same-address pending installation affects only pending state. A same-address
promotion replaces the active state and discards the displaced active nonce
owner. Other pending removal never evicts or alters that active session.

### Retained-Object Identity

Operations that receive a pending or active object first verify that the exact
object is still retained at the expected address. A replaced,
capacity-evicted, promoted, removed, or address-mismatched handle is rejected
before mutation or nonce access.

If the handle is current when the operation begins but has reached the exact TTL
boundary, normal cleanup removes and accounts for it once.

## Data-Nonce Lifecycle

Nonce identity is scoped to one pending or active owner. Identical 12-byte
values in different owners are independent.

For ordinary active DATA, the `aismixer` secure listener:

1. obtains the active address-bound session;
2. parses the 12-byte nonce;
3. rejects a retained replay before decryption;
4. decrypts and decodes the JSON;
5. verifies that `source_id` matches the authenticated station;
6. validates the message type and required field;
7. admits the nonce;
8. touches the session;
9. performs the ping or NMEA action.

A pending confirmation follows the same admit-after-validation rule, but its
nonce is admitted to the pending owner before promotion and then moves with that
owner into active state. A failed decrypt, invalid JSON document, source
mismatch, unsupported message type, missing required field, or invalid
confirmation does not record a new nonce or touch an active session.

Nonce admission removes the owner's expired ordered front prefix first. If that
nonce set remains full, it evicts exactly the oldest live nonce before admitting
the new one. A replay does not refresh nonce TTL.

Replacing, expiring, or capacity-evicting an owner discards all nonces retained
by it. Promotion is the exception: it transfers the pending set intact. Removed
nonces are counted as owning-session discards, not also as nonce expiry or
nonce-capacity eviction.

Nonce replay protection is retention-bounded. A nonce can be admitted again
after its 300-second record expires or after it is evicted for capacity, even if
valid activity keeps an active session alive. This is not session-long or
indefinite nonce memory.

## Removal Reasons And Statistics

Each removed record has one lifecycle reason. The secure state distinguishes:

- handshake replay expiry and capacity eviction;
- pending-session expiry, capacity eviction, live replacement, and promotion;
- active-session expiry, capacity eviction, and live replacement;
- data-nonce expiry, per-owner capacity eviction, and owning-session discard.

`stats()` returns an immutable point-in-time `SecureStateStats` snapshot with:

- accepted, rejected, replayed, expired, capacity-evicted, created, replaced,
  promoted, touched, and owning-session-discarded lifecycle counters as
  applicable;
- current and peak handshake replay counts;
- current and peak pending- and active-session counts;
- current and peak aggregate retained data-nonce counts across both stores.

A statistics read does not observe a clock, perform cleanup, or expose mutable
state. An earlier snapshot does not change after later state activity.

These component-local `SecureState` snapshots support inspection, regression
testing, and future differential conformance. The `runtime.statistics*`
methods expose separate stage, processor, egress, and traffic metrics rather
than this detailed secure lifecycle object. Neither interface is a persistent
or time-series exporter.

## Cleanup, Restart, And Process Scope

Cleanup is traffic-driven:

- allowed traffic initiates pending- and active-session expiry cleanup;
- verified handshake replay admission initiates replay-record cleanup;
- nonce operations on a live pending or active owner initiate cleanup of that
  owner's nonce set.

There is no background secure-state cleanup timer. Logical expiry still uses the
exact TTL boundary even when physical removal waits for later traffic.

All secure state is:

- in memory;
- local to one Python process;
- shared only within that process's module-wide owner;
- not persisted;
- not distributed or synchronized with another process;
- lost when the `aismixer` service restarts.

## Identity Used After Decryption

The encrypted JSON `source_id` must match the station identity retained in the
session. An accepted secure NMEA payload becomes an `IngressFrame` with the
routing identity:

```text
udpsec:<authenticated-station-id>
```

`sec_inputs[].id` may supply an output TAG `s` alias, but it does not replace
the authenticated routing identity. Routing `source_id`, the peer address, and
TAG `s` are separate concepts.

## Forward-Secrecy Scope

Once a completed session's ephemeral private keys and raw shared secret are no
longer retained, later compromise of a long-term identity key does not by itself
reconstruct that session's directional keys. This qualified forward-secrecy
property follows from fresh ephemeral ECDHE and is supported by engineering
validation.

It does not protect an endpoint whose process or memory is compromised, protect
future sessions while an identity key is under an attacker's control, or recover
confidentiality for session material already exposed from an endpoint. The
implementation does not claim mathematical verification of the complete
protocol.

## Adjacent Security Boundaries

### Unix Runtime-Control Socket

The local runtime-control socket is opt-in. Routing operations and read-only
runtime statistics share the same filesystem ownership, group, mode, and
parent-directory authorization boundary. There is no application-level control
token. Generation checks prevent stale routing updates; they do not
authenticate users.

### Key And Configuration Files

Station private keys remain on their stations. The `aismixer` service stores
authorized station public keys and its server private key. Operators must
protect private keys and deployment configuration with restrictive ownership
and permissions.
The conventional-Linux systemd units do not yet define a dedicated `User=`,
`Group=`, or `DynamicUser=` account. The current OpenWrt init scripts likewise
do not select an alternate procd user; see
[OpenWrt Deployment](OpenWrt-Deployment).

## Current Non-Claims

The implemented security model does not provide or claim:

- semantic AIS truth, vessel identity validation, or spoof detection;
- cryptographic identity from a UDP source address, alias, listener ID, or TAG;
- guaranteed UDP delivery, ordering, retransmission, or transactional delivery;
- session migration after a client source-address or source-port change;
- complete denial-of-service resistance;
- confidentiality for IP addresses, packet timing, packet lengths, or the
  cleartext ClientHello station ID;
- authentication of `NOSESSION` hints;
- certificates, PKI revocation, or algorithm agility;
- indefinite replay or nonce history;
- durable or cross-process secure state;
- background cleanup;
- a YAML interface for secure-state capacities;
- a persistent or push metrics exporter;
- protection of a compromised endpoint or future sessions while an identity
  key remains compromised;
- application-level authentication for the Unix runtime-control socket.

## Source Documentation

- [Security policy](https://github.com/iliyan85/aismixer/blob/main/SECURITY.md)
- [Behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md)
- [`nmea_sproxy` operator guide](https://github.com/iliyan85/aismixer/blob/main/nmea_sproxy/README.md)
- [Current UDPSEC server implementation](https://github.com/iliyan85/aismixer/blob/main/aismixer_secure.py)
- [Current station-side proxy implementation](https://github.com/iliyan85/aismixer/blob/main/nmea_sproxy/nmea_sproxy.py)
- [Secure UDP and `nmea_sproxy`](Secure-UDP-and-nmea-sproxy)
