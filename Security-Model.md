# UDPSEC Security and State

UDPSEC is AISMixer's authenticated encrypted UDP transport between a configured
station and the mixer. It is an AISMixer project protocol, not an external
standard.

This page explains the implemented server-side security boundary and the
process-local replay, session, and nonce state. The
[behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md#11-secure-local-state)
remains normative for exact observable semantics.

## Security Boundary

UDPSEC provides mutual key-based authentication during the handshake and
authenticated encryption for AIS data and ping/pong traffic. A station
authenticates with its configured identity key, and the station verifies the
configured AISMixer public key.

The boundary is deliberately narrower than AIS truth validation:

| Signal or surface | What it establishes | What it does not establish |
| --- | --- | --- |
| UDPSEC station key | Possession of an authorized station private key | Vessel identity, radio origin, or physical accuracy of AIS data |
| AES-GCM packet validation | Integrity and confidentiality within the active UDPSEC session | Semantic truth of the decrypted payload |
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

The current protocol uses:

- ECDSA with the P-256 curve and SHA-256 for station and server handshake
  signatures;
- ECDH using the configured station and server keys;
- a 32-byte session key derived with SHA-256 from the ECDH shared secret and
  both handshake signatures;
- AES-GCM with a 12-byte random nonce and `NMEA` as additional authenticated
  data for secure JSON packets.

The signed current-handshake payload contains the protocol prefix, station ID,
and eight-byte timestamp. AISMixer accepts the timestamp when:

```text
abs(server_wall_time - transmitted_timestamp) <= 30 seconds
```

The boundary is inclusive. A difference of exactly 30 seconds is accepted.

These statements describe the current compatibility protocol. They do not claim
ephemeral ECDH, forward secrecy, HKDF, a standards-defined key schedule, or a
new versioned handshake transcript.

The server's `NOSESSION` response is different from encrypted traffic. It is an
unauthenticated reconnect hint. The current proxy acts on it only when it comes
from the configured remote address and port.

## Clock Ownership

Wall and monotonic time have separate responsibilities:

| Clock | Current uses |
| --- | --- |
| Wall clock | Handshake timestamp freshness, pong timestamps, and timestamped diagnostics |
| Monotonic clock | Handshake replay TTL, session creation and last activity, session TTL, data-nonce TTL, and local capacity order |

One monotonic observation is used for all local-state decisions associated with
an allowed received packet. The ingress network policy runs first. A denied
packet performs no secure-state clock read, session cleanup, state mutation, or
cryptographic work, and receives no `NOSESSION` response.

For all process-local UDPSEC TTL state:

> State is live while `age < ttl` and expires when `age >= ttl`.

Wall-clock movement cannot expire, revive, or extend replay records, sessions,
or nonce records.

## State Ownership And Limits

One `SecureState` object owns handshake replay records, active sessions,
per-session accepted data nonces, lifecycle ordering, and statistics. Production
uses one module-wide owner shared by the secure listeners in the process.
Injected owners and clocks are programmatic testing seams, not YAML operator
settings.

| State | Identity | TTL | Capacity | Duplicate or activity effect | Durable |
| --- | --- | ---: | ---: | --- | --- |
| Handshake replay record | Framed hash of station ID, transmitted timestamp, and exact client signature | 60 seconds | 100,000 process-wide | Duplicate rejection does not refresh TTL | No |
| Active session | Exact peer socket address, with exact retained-object checks for handle operations | 300 seconds since last valid activity | 100,000 process-wide | Valid activity refreshes `last_seen` and moves the session to most-recent | No |
| Accepted data nonce | Exact 12-byte nonce within its owning session | 300 seconds since nonce admission | 100,000 per session | Replay rejection does not refresh TTL or touch the session | No |

There is no smaller process-wide data-nonce quota in addition to the per-session
limit. Current and peak nonce statistics aggregate retained records across all
sessions.

These are hard production defaults in the Python implementation. They are not
the optional `None` capacities used by the deduplicator and multipart assembler,
and they are not currently exposed as YAML configuration.

## Handshake Replay Lifecycle

The replay identity contains:

- the authorized station ID;
- the transmitted timestamp;
- the exact client signature.

The network address is not part of this identity. Replaying the same verified
handshake from another address therefore produces the same replay key.

Admission happens in this order:

1. the packet passes the listener network policy;
2. one monotonic time is observed and expired-session prefix cleanup runs;
3. wall-clock freshness is checked;
4. the station ID is found in the authorized-key map;
5. the station signature is verified;
6. the replay key is admitted;
7. server signing, ECDH, session installation, and the response follow.

If a server-side step fails after replay admission, the accepted replay record
remains retained. A retry cannot erase the fact that the verified handshake was
already consumed.

Replay admission first removes the expired ordered front prefix. If capacity is
still full, it evicts exactly the oldest live record before admitting the new
one. A live duplicate is rejected without refreshing its expiry.

This is bounded replay memory. A record is no longer remembered after its
60-second TTL or a capacity eviction. Documentation must not describe it as
indefinite replay history.

## Secure Session Lifecycle

An active session retains:

- the exact peer socket address;
- the authenticated station ID;
- its AES-GCM owner;
- monotonic creation and last-seen times;
- its private data-nonce set.

Sessions are ordered from least to most recently active. Installation and valid
activity place a session at the most-recent end. The 300-second TTL is an
inactivity TTL, not a maximum session lifetime: continued valid activity can
keep a session alive.

The following count as activity:

- a valid matching legacy `KEEPALIVE` packet;
- a fully validated encrypted ping;
- a fully validated encrypted NMEA packet.

The current `nmea_sproxy` uses encrypted ping/pong liveness. The server also
retains compatibility support for the text `KEEPALIVE|station_id|timestamp`
packet. That legacy keepalive is accepted by address and matching station ID;
its timestamp is parsed but is not a cryptographic freshness check.

Malformed, mismatched, expired, replayed, or otherwise invalid traffic does not
touch the session.

### Cleanup And Capacity

After network policy accepts any packet, including a handshake or unknown packet
type, the server removes the expired least-recent session prefix before
packet-type-specific handling. An expired session may remain physically stored
until allowed traffic arrives, but an exactly expired directly addressed
session is never treated as active.

Session installation applies these rules:

1. remove expired sessions;
2. if the same address still has a live session, replace it;
3. otherwise, if capacity is full, evict exactly the least-recently-active live
   session;
4. install the new session at the most-recent end.

A live same-address replacement discards that session's nonce state without
evicting an unrelated session. If the old same-address session is already
expired, its removal is counted as expiry rather than replacement. Equal
timestamps are resolved by deterministic activity order.

### Retained-Object Identity

Operations that receive a session object first verify that the exact object is
still retained at the expected address. A replaced, capacity-evicted, removed,
or address-mismatched handle is rejected before cleanup, ordering changes,
nonce access, or statistics changes.

If the handle is current when the operation begins but has reached the exact TTL
boundary, normal cleanup removes and accounts for it once.

## Data-Nonce Lifecycle

Nonce identity is scoped to the owning session. Identical 12-byte values in two
different sessions are independent.

For a secure data packet, AISMixer:

1. obtains the active address-bound session;
2. parses the 12-byte nonce;
3. rejects a retained replay before decryption;
4. decrypts and decodes the JSON;
5. verifies that `source_id` matches the authenticated station;
6. validates the message type and required field;
7. admits the nonce;
8. touches the session;
9. performs the ping or NMEA action.

A failed decrypt, invalid JSON document, source mismatch, unsupported message
type, or missing required field does not record the nonce and does not touch the
session.

Nonce admission removes the expired ordered front prefix first. If its owning
session's nonce set remains full, it evicts exactly the oldest live nonce before
admitting the new one. A replay does not refresh nonce TTL.

Replacing, expiring, or capacity-evicting a session discards all nonce records
physically retained by that session. Such records are counted as
owning-session discards, not also as nonce expiry or nonce-capacity eviction.

Nonce replay protection is retention-bounded. A nonce can be admitted again
after its 300-second record expires or after it is evicted for capacity, even if
valid activity has kept the session alive. This page therefore does not claim
session-long or indefinite nonce memory.

## Removal Reasons And Statistics

Each removed record has one lifecycle reason. The secure state distinguishes:

- handshake replay expiry and capacity eviction;
- session expiry, capacity eviction, and live replacement;
- data-nonce expiry, per-session capacity eviction, and owning-session discard.

`stats()` returns an immutable point-in-time `SecureStateStats` snapshot with:

- accepted, rejected, replayed, expired, capacity-evicted, created, replaced,
  touched, and owning-session-discarded lifecycle counters as applicable;
- current and peak handshake replay counts;
- current and peak session counts;
- current and peak aggregate retained data-nonce counts.

A statistics read does not observe a clock, perform cleanup, or expose mutable
state. An earlier snapshot does not change after later state activity.

These snapshots support inspection, regression testing, and future differential
conformance. They are not currently a complete runtime metrics-export system.

## Cleanup, Restart, And Process Scope

Cleanup is traffic-driven:

- allowed traffic initiates session-expiry cleanup;
- verified handshake replay admission initiates replay-record cleanup;
- nonce operations on a live session initiate cleanup of that session's nonce
  set.

There is no background secure-state cleanup timer. Logical expiry still uses the
exact TTL boundary even when physical removal waits for later traffic.

All secure state is:

- in memory;
- local to one Python process;
- shared only within that process's module-wide owner;
- not persisted;
- not distributed or synchronized with another process;
- lost when AISMixer restarts.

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

## Adjacent Security Boundaries

### Unix Routing-Control Socket

The local routing-control socket is opt-in. Filesystem ownership, group, mode,
and parent-directory access are its current authorization boundary. There is no
application-level control token, and generation checks prevent stale updates
rather than authenticate users.

### Key And Configuration Files

Station private keys remain on their stations. AISMixer stores authorized
station public keys and its server private key. Operators must protect private
keys and deployment configuration with restrictive ownership and permissions.
The installed services do not yet define a dedicated `User=`, `Group=`, or
`DynamicUser=` account.

## Current Non-Claims

The implemented security model does not provide or claim:

- semantic AIS truth, vessel identity validation, or spoof detection;
- cryptographic identity from a UDP source address, alias, listener ID, or TAG;
- reliable or transactional delivery over UDP;
- session migration after a client source-address or source-port change;
- indefinite replay or nonce history;
- durable or cross-process secure state;
- background cleanup;
- a YAML interface for secure-state capacities;
- a metrics exporter;
- ephemeral ECDH, forward secrecy, or HKDF;
- application-level authentication for the Unix routing-control socket.

## Source Documentation

- [Security policy](https://github.com/iliyan85/aismixer/blob/main/SECURITY.md)
- [Behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md)
- [`nmea_sproxy` operator guide](https://github.com/iliyan85/aismixer/blob/main/nmea_sproxy/README.md)
- [Current UDPSEC server implementation](https://github.com/iliyan85/aismixer/blob/main/aismixer_secure.py)
- [Current station-side proxy implementation](https://github.com/iliyan85/aismixer/blob/main/nmea_sproxy/nmea_sproxy.py)
- [Secure UDP and `nmea_sproxy`](Secure-UDP-and-nmea-sproxy)
