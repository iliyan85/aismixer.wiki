# Mobile Session Continuity

Mobile stations on vessels and vehicles lose packets, switch cells and
interfaces, and sit behind NAT or carrier-grade NAT (CGNAT) that may change
their public IP address or UDP port. UDPSECv2 keeps a station's session through
ordinary mobile disruption where it can prove the peer is still the same
authenticated endpoint, and falls back to a fresh authenticated handshake where
it cannot.

> **Release status.** The behaviour on this page is in the v0.3.0 release and
> in the OpenWrt `0.3.0-r1` packages built from it. v0.2.1 and the OpenWrt
> `0.2.1-r4` packages end the session after one unanswered keepalive and treat
> every address change as a new session, and they do not interoperate with
> v0.3.0 over UDPSEC: upgrade and roll back the mixer and its stations
> together. What has been observed in the field, and what only in tests, is
> under [Evidence boundary](#evidence-boundary). See
> [Release and Compatibility](Release-and-Compatibility).

Protocol background is on [UDPSECv2 Secure Transport](UDPSECv2). Exact rules
are normative in the
[behavioural contract, section 11](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md#11-secure-local-state).

## Three situations, three mechanisms

| Class | Situation | Mechanism | Session |
| --- | --- | --- | --- |
| **A** | Temporary loss on the **same** public address and port | Liveness recovery | Kept |
| **B** | Public address or port **changes** while the session is still alive | Authenticated path migration | Kept |
| **C** | Terminal or long outage, restart, or expired session | Fresh authenticated establishment | New session |

The order of preference is: **liveness recovery first, path migration second,
fresh establishment last.**

### Why the distinction matters

- **A cellular handover does not necessarily change the public tuple.** Road
  runs over direct IPv6 and over IPv4 behind CGNAT showed the observed public
  address and port staying the same through long stretches of driving, while
  sessions were still being re-established under the earlier
  one-missed-keepalive rule. The dominant failure was same-tuple loss, not an
  address change.
- **Treating every missed keepalive as a migration is wrong.** When nothing on
  the path changed, there is no new address to validate; the right response is
  to ask again.
- **Treating every interruption as a new session is unnecessarily
  disruptive.** A fresh handshake replaces the session, its key epoch, and its
  path state, and costs a full signed exchange for what was often one lost
  datagram.

## Class A — liveness recovery

The station sends an encrypted keepalive ping whenever `keepalive_interval`
(default 30 seconds) passes with no ping outstanding. The mixer answers every
ping on the session's active path with an encrypted pong.

- **One logical ping at a time.** At most one keepalive ping is outstanding,
  and it is never replaced by a later sequence number.
- **Retransmit, do not give up.** If the ping is still unanswered at its own
  keepalive deadline, the station retransmits the *same* ping — same sequence
  number, freshly encrypted with a fresh nonce — and repeats every
  `min(5 s, keepalive_interval)` until it is answered.
- **Forwarding continues.** NMEA sentences keep flowing while liveness is in
  doubt.
- **Only authenticated evidence counts.** Liveness evidence is a matching pong,
  the first verified reply or the commit of an in-session key refresh, or a
  matched path-migration acknowledgement. Plaintext, forged, mismatched, and
  ICMP-derived signals are never evidence.
- **One terminal bound.** The session ends only when `peer_timeout` (default
  90 seconds) has passed since the last qualifying authenticated evidence.
  An answer that has already arrived when that deadline is checked is counted
  first; the station reads at most 16 waiting datagrams before deciding.
- **Immediate fresh attempt.** If the bound is reached with a ping
  outstanding, the station ends the session and immediately makes one fresh
  handshake attempt; later failed attempts wait `reconnect_delay`. (If
  `keepalive_interval` is not shorter than `peer_timeout`, no ping may be
  outstanding at the bound, and the station waits `reconnect_delay` first.)

With the defaults, a single lost ping or pong costs one retransmission about
60 seconds after the last evidence, answered within one round trip in the same
session. A peer that stays silent for 90 seconds leads to a fresh handshake.

### Local network errors during an interface switch

A momentary local error while an interface or route changes — "Network is
unreachable", no route to host, network or host down, a vanished source
address, no buffer space, or an ICMP-derived refusal or reset — does not end
the session by itself:

- the sentence whose send failed is dropped and is not resent;
- reading local input pauses for one retry interval, so unread lines wait in
  the input adapter's own bounded queue, and a fast feed can overflow it and
  lose lines;
- a keepalive transmission then re-probes the path before input resumes; and
- a persistent outage still ends at the `peer_timeout` bound.

Any other socket error ends the session and waits `reconnect_delay`.

## Class B — authenticated path migration

When the station's public address or port changes while its session is alive
(for example after a NAT or CGNAT rebinding), the **mixer** decides whether to
move the session. The station never moves the mixer's path itself, and a new
address gains nothing without authentication and proof.

```text
station traffic from new address B (authenticated, current key epoch)
        |
mixer: B becomes the session's one candidate path
        |      (NMEA from B is accepted; replies still go to active path A)
        |
mixer -> B : PATH_CHALLENGE (fresh token, path generation)
        |      retried with the same token: at most 4 sends in total,
        |      at least 2 s apart, inside a fixed 10 s candidate lifetime
        |
station -> mixer : PATH_RESPONSE (echoes token and generation)
        |
mixer: response came FROM B, token, generation and key epoch match
        -> commit: active path = B, A retired for a 5 s grace
        |
mixer -> B : PATH_ACK
```

Rules that keep migration safe:

- **Authentication first.** Source policy (`allow_from`) is checked before
  anything else, so a mobile station needs a `sec_inputs` `allow_from` list
  that covers every public address it may use, or no list. Off-path traffic
  gets one decryption attempt under the
  session's *current* key epoch; a retiring or pending epoch can never open or
  prove a migration.
- **One live candidate.** Each session has at most one candidate path. A
  newer candidate from a third address replaces the older one, with a fresh
  token and a higher path generation; there is no queue and no address
  history.
- **Return routability.** The commit requires a valid `PATH_RESPONSE` that
  arrives *from* the candidate address and carries the exact token and
  generation, under the exact key epoch the candidate was opened under, with a
  nonce that passes replay admission. Knowing the token is not enough; a
  response from any other address commits nothing.
- **No outbound authority before proof.** The candidate receives only its own
  challenges: a ping from it gets no pong, and key-refresh or close requests
  are not accepted from it. Ordinary replies keep going to the active path
  until the commit.
- **Bounded, fixed-deadline retries.** The challenge is resent with the same
  token, generation, and epoch — freshly encrypted each time — at about t0,
  t0 + 2, t0 + 4, and t0 + 6 seconds. The 10-second candidate lifetime is
  never extended by a retry, a failed send, or more traffic. Once the four
  sends are spent, a delayed response still commits until the deadline.
  **Retry improves challenge delivery; it never grants authority.**
- **Atomic commit.** The new path becomes active in one step; there is never a
  moment with two outbound paths. The old path is kept as a *retired* path for
  5 seconds so late in-flight NMEA and pings are still accepted, but it gets no
  replies and cannot become active again without a new challenge cycle.
- **The session is unchanged.** Locator, key epoch, replay ledgers, multipart
  reassembly, and creation time stay the same. A lost `PATH_ACK` does not roll
  the mixer back.
- **No commit onto another session's path.** If the target address already
  belongs to a different live session on the same listener, nothing is
  committed.

On the station:

- every valid challenge is answered with a fresh `PATH_RESPONSE`;
- a challenge is not liveness evidence;
- a `PATH_ACK` that matches the station's recorded response is fresh liveness
  evidence and clears the keepalive ping that was outstanding when that
  response was sent, if it is still outstanding; it never resets the session
  age, the refresh schedule, or the keepalive schedule; and
- until the commit, pings sent from the new address get no pong, so a ping may
  stay outstanding and be retransmitted; after the commit, pongs reach the new
  address.

If a candidate expires without proof, later traffic from the new address opens
a new candidate with a new token, generation, and lifetime. If no proof ever
succeeds, the station eventually reaches its `peer_timeout` bound and Class C
applies. Migration needs a live session at **both** ends.

## Class C — fresh authenticated establishment

A fresh signed handshake creates a new session (new locator, key epoch 0,
path generation 0). It is the correct path when:

- the station reached its `peer_timeout` bound;
- the mixer restarted, so it no longer knows the session locator and silently
  drops its packets;
- the mixer expired the session after 300 seconds without valid traffic;
- a peer sent an authenticated graceful close;
- the current key epoch's replay ledger was exhausted; or
- the station process restarted.

The mixer removes the old session on its own: it is replaced if the new
handshake is confirmed from the same address, and otherwise expires when idle.
A long outage typically shows repeated handshake errors such as
`Handshake send error: [Errno 101] Network is unreachable` every
`reconnect_delay` seconds, then a new confirmed session once the network
returns. A different public port after such an outage is a new session, not a
failed migration.

## How the mechanisms compose

- **Key refresh invalidates stale migration authority.** A candidate is bound
  to the key epoch it was opened under. If a key-epoch refresh commits first,
  that candidate can no longer commit and its retries stop; the next packet
  under the new epoch opens a fresh candidate.
- **Session removal ends everything.** Expiry, close, nonce exhaustion, or
  shutdown discards the candidate and retired paths and cancels pending
  challenge retries. A late response or acknowledgement cannot resurrect the
  session.
- **Station liveness and mixer migration are separate authorities.** Mixer
  migration state never changes the station's `peer_timeout` rule. A matching
  `PATH_ACK` read before the station's terminal verdict counts as evidence; one
  read later is ignored.
- **A new session inherits no migration state.** Challenges for an old
  session have no effect on its replacement.
- **Timers stay independent.** Migration does not postpone a key refresh, and
  a refresh does not extend a candidate lifetime or a retired-path grace.
- **No payload recovery.** None of these mechanisms buffers, resends, or
  replays NMEA.

## Telling the classes apart

| Class | Station log and status | Mixer log |
| --- | --- | --- |
| A, recovered | `Secure session liveness suspect: keepalive ping #N ...` then `... liveness recovered ...`; same `session` label, `observed` and `path_gen` unchanged | No path-candidate lines |
| A, local errors | `Secure ... failed transiently (...); keeping the session ...` then `Secure session network path usable again ...` | — |
| B | `Secure session path migration acknowledged by peer.`; same `session` label, new `observed`, higher `path_gen` | `[+] Path candidate OPENED ...`, possibly `[+] Path challenge RETRY n/4`, then `[+] Path migration COMMITTED ... old=... new=...` |
| B, unproved | `liveness suspect` without `recovered`; if no later candidate commits, the Class C lines at `peer_timeout` | `[+] Path candidate OPENED` then `[+] Path candidate EXPIRED` without `COMMITTED` |
| C | `Secure session liveness unresolved; starting authenticated re-handshake.` or handshake errors, then `Mutual ECDHE session confirmed.`; new `session` label with `epoch=0 path_gen=0` | `[+] Confirmed secure session for <station> @ <address>` |

Diagnostic lines never contain keys, nonces, or challenge tokens, and nothing
displayed feeds back into liveness, migration, or keys. The mixer prints
`[+] Committed UDPSEC path migration for <station> @ <address>` directly for
every committed migration. Its path-candidate, challenge-retry,
`Path migration COMMITTED`, and path-expiry lines go through a bounded
best-effort queue: some can be lost during bursts or blocked log output, and
an `EXPIRED` line can appear up to about 30 seconds late, so a missing queued
line does not prove that nothing happened. See
[Troubleshooting](Troubleshooting#liveness-and-migration) for actions.

## Evidence boundary

| Behaviour | Status |
| --- | --- |
| Class A, same-tuple liveness recovery | **Field observed with an earlier development build.** With a build taken after liveness recovery was implemented but before the v0.3.0 tag (operator report), one logical session survived a complete road run; one keepalive exchange needed one retransmission and recovered inside the same session, with the observed public address and port unchanged and `path_gen=0`. |
| Class B, live tuple-change migration | **Project-test validated, not yet field proven.** Unit and integration tests, plus end-to-end tests that drive the real `nmea_sproxy` and `aismixer` network loops together across a simulated NAT/CGNAT address change, cover bounded challenge retransmission, key refresh, and multipart reassembly across the change. No real roaming event has yet shown a live session migrating. |
| Class C, fresh establishment after a long outage | **Field observed with an earlier development build.** Before liveness recovery was implemented, a deliberate multi-minute Wi-Fi loss ended in a fresh authenticated session once the network returned, with a new CGNAT public port (operator report). |

A planned roaming road test may add Class B field evidence later; it is useful
evidence, and it was not a condition of the v0.3.0 release. The recorded field
runs predate the v0.3.0 tag and the OpenWrt `0.3.0-r1` packages, and no
verification of liveness recovery or path migration on OpenWrt is documented.
The project does not claim lossless continuity, identical behaviour on every
carrier or NAT, or that any session survives every outage. Specialists can
find the dated provenance in the
[recovery baseline](https://github.com/iliyan85/aismixer/blob/main/tests/udpsec_recovery/UDPSEC_V2_RECOVERY_BASELINE.md#14-recovery-campaign-closure-mp4-a).

## Tuning notes

- `keepalive_interval`, `peer_timeout`, `session_refresh_interval`, and
  `reconnect_delay` are station settings in `nmea_sproxy` configuration. No
  ratio between them is enforced; the defaults are 30, 90, 0, and 5 seconds.
- A shorter `keepalive_interval` detects loss sooner and refreshes NAT and
  CGNAT mappings more often, at the cost of more traffic. If a carrier's UDP
  mapping still expires between pings, the next packet arrives from a new
  public port and is handled as a Class B candidate.
- The mixer-side bounds (10-second candidate lifetime, four challenge sends,
  2-second spacing, 5-second retired grace, 300-second idle expiry) are fixed
  process constants, not configuration. Because of the 300-second idle
  expiry, a `peer_timeout` above 300 seconds cannot keep a session through a
  longer outage.

## Further reading

- [UDPSECv2 Secure Transport](UDPSECv2)
- [Secure UDP and `nmea_sproxy`](Secure-UDP-and-nmea-sproxy)
- [Troubleshooting](Troubleshooting)
- [Security Model](Security-Model)
- [`nmea_sproxy` operator guide: UDPSECv2 sessions](https://github.com/iliyan85/aismixer/blob/main/nmea_sproxy/README.md#-udpsecv2-sessions)
