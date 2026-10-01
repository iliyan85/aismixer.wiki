# Release and Compatibility

AISMixer is in active pre-1.0 development; pre-1.0 releases may still change
configuration and interfaces. This page states which release lines exist, what
the current source adds, and which UDPSEC endpoints can talk to each other.

## Current status

| Item | Status |
| --- | --- |
| Latest tagged release | **v0.2.1** |
| Published OpenWrt packages | **`0.2.1-r4`** for OpenWrt 25.12, built from the pinned v0.2.1 release source; feeds for `x86_64` and `mips_24kc` |
| Current `main` | Contains **unreleased** UDPSECv2 session-continuity work |
| Next release | Not yet tagged; its version has not been chosen |

A source checkout of `main` is therefore newer than both the latest tag and the
published packages. Debian and Raspberry Pi OS installations made from a fresh
`git clone` run current `main`; OpenWrt installations from the AISMixer feed run
v0.2.1 code.

Security fixes target `main`; see the
[security policy](https://github.com/iliyan85/aismixer/blob/main/SECURITY.md).
Release history is in the
[changelog](https://github.com/iliyan85/aismixer/blob/main/CHANGELOG.md) and on
the [releases page](https://github.com/iliyan85/aismixer/releases).

## What current `main` adds beyond v0.2.1

All of the following are in the current source and not in a tagged release or
in the `0.2.1-r4` packages:

- UDPSEC protocol version `2` handshakes and session identity by a
  mixer-issued session locator instead of the station's public address and
  port;
- in-session key-epoch refresh: `session_refresh_interval` above zero renews
  keys inside the same session instead of performing a new handshake;
- authenticated path migration with bounded challenge retransmission;
- liveness recovery: an unanswered keepalive is retransmitted, and only
  `peer_timeout` without authenticated evidence ends the session;
- tolerance of transient local network errors, such as "Network is
  unreachable", inside the liveness bound; and
- field diagnostics: session, key-epoch, observed-endpoint, and path-generation
  fields on the station's `Runtime:` line, and path-migration log lines on the
  mixer.

See [UDPSECv2 Secure Transport](UDPSECv2) and
[Mobile Session Continuity](Mobile-Session-Continuity).

## UDPSEC compatibility matrix

| Endpoint A | Endpoint B | Expected UDPSEC compatibility |
| --- | --- | --- |
| v0.2.1 source or `0.2.1-r4` package | v0.2.1 source or `0.2.1-r4` package | **Compatible** — same release line |
| Current `main` source | Current `main` source | **Compatible** — current source line, both ends built from the same source |
| v0.2.1 source or `0.2.1-r4` package | Current `main` source | **Not interoperable** |
| v0.1.0 | Any later release | **Not interoperable** — v0.2.0 replaced the handshake |

Notes:

- There is no compatibility mode, negotiation, or automatic downgrade. A
  mismatched pair simply never completes a session.
- "Current `main`" is not a release. Unreleased source snapshots from
  different points in development are not promised to interoperate with each
  other; build both ends from the same source.
- Compatibility of the next release will be fixed only when that release is
  tagged.
- Explicit plain UDP relations carry bare NMEA sentences and are not affected
  by the UDPSEC wire format, but they have none of UDPSEC's protection.

## Mixed deployments

A common trap is a Debian or Raspberry Pi mixer installed from current `main`
with OpenWrt stations running `0.2.1-r4` packages, or the reverse. Those UDPSEC
relations do not work. Choose one of:

1. **Run every UDPSEC endpoint from the same source.** Install both
   `aismixer` and `nmea_sproxy` from the same checkout on Debian-family hosts.
   OpenWrt packages containing the current UDPSEC work need a later release.
2. **Keep the whole relation on v0.2.1.** Use the OpenWrt `0.2.1-r4` packages
   and install any Debian-family endpoint from the `v0.2.1` tag of the
   repository.
3. **Use explicit plain UDP only inside a trusted boundary** such as a
   controlled LAN or VPN, accepting that it provides no UDPSEC
   authentication, encryption, replay protection, or liveness.

Upgrades have no mixed-version window. Plan one maintenance window, upgrade the
mixer and every station of the affected relations, restart the proxies (the
`nmea_sproxy` updater does not restart them), and confirm
`Mutual ECDHE session confirmed.` on each station.

## Behaviour differences between the release lines

| Behaviour | v0.2.1 / `0.2.1-r4` | Current `main` |
| --- | --- | --- |
| Active session identity | Listener plus the station's exact public address and port | Listener plus mixer-issued session locator |
| One unanswered keepalive | Session ends at the next keepalive deadline (about 60 s with defaults); immediate fresh handshake | Same ping retransmitted; session ends only after `peer_timeout` without authenticated evidence |
| Local send error such as "Network is unreachable" | Ends the session | Tolerated inside the liveness bound |
| Public address or port change | Old session is lost; fresh handshake | Authenticated path migration keeps the session |
| `session_refresh_interval` above zero | Periodic fresh handshake (new session) | In-session key-epoch refresh (same session) |
| Encrypted best-effort close, no plaintext `NOSESSION` | Yes | Yes |
| DATA nonces retained for the whole key epoch | Yes | Yes |

The processing pipeline, routing, TAG handling, deduplication, runtime control,
and runtime statistics behave the same on both lines for operators; current
`main` additionally ties UDPSEC multipart reassembly to the session rather than
to the station's address.

## Checking what you run

- OpenWrt: `apk list -I | grep -E '^(aismixer|nmea_sproxy)'` shows the
  installed package revision.
- Source installations: in the checkout the runtime was installed from,
  `git describe --tags` prints `v0.2.1` for the tagged release and a longer
  string such as `v0.2.1-<n>-g<commit>` for a later `main` snapshot.
- On a UDPSEC station, the current `main` `Runtime:` line shows an 8-hex
  `session=` label plus `epoch=`, `peer=`, `observed=`, and `path_gen=`; the
  v0.2.1 line shows only `session=up` or `session=down`.

## When the next release is tagged

Packages containing the current UDPSEC work need a later release. At that
release the OpenWrt recipe is repinned to the new release source and the
package feeds are rebuilt. This page, [Home](Home), and
[OpenWrt Deployment](OpenWrt-Deployment) will then be updated with the new
version and package revision.

## Related pages

- [UDPSECv2 Secure Transport](UDPSECv2)
- [OpenWrt Deployment](OpenWrt-Deployment)
- [Installation and Operations](Installation-and-Operations)
- [Testing and Compatibility](Testing-and-Compatibility)
- [Changelog](https://github.com/iliyan85/aismixer/blob/main/CHANGELOG.md)
