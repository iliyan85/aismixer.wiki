# Release and Compatibility

AISMixer is in active pre-1.0 development; pre-1.0 releases may still change
configuration and interfaces. This page states which release lines exist, what
v0.3.0 adds over v0.2.1, and which UDPSEC endpoints can talk to each other.

## Current status

| Item | Status |
| --- | --- |
| Latest tagged release | **v0.3.0** ([release notes](https://github.com/iliyan85/aismixer/releases/tag/v0.3.0)), a signed annotated tag |
| Published OpenWrt packages | **`0.3.0-r1`** for OpenWrt 25.12, a package revision of the v0.3.0 source built from the tag's commit; signed feeds for `x86_64` and `mips_24kc`, whose indexes list only `0.3.0-r1` |
| Previous release line | v0.2.1 and its `0.2.1-r4` packages; the archived `0.2.1-r4` files remain downloadable by exact file name for a verified rollback ([OpenWrt Deployment](OpenWrt-Deployment#rollback)) |
| Next release | Not yet tagged; its version has not been chosen |

OpenWrt installations from the AISMixer feeds now install `0.3.0-r1` and run
v0.3.0 code; devices not yet upgraded keep their earlier revision. Debian and
Raspberry Pi OS installations made from a fresh `git clone` run current
`main`, which can move ahead of the latest release; check out the `v0.3.0` tag
before installing to run exactly the release.

Security fixes target `main`; see the
[security policy](https://github.com/iliyan85/aismixer/blob/main/SECURITY.md).
Release history is in the
[changelog](https://github.com/iliyan85/aismixer/blob/main/CHANGELOG.md) and on
the [releases page](https://github.com/iliyan85/aismixer/releases).

## What v0.3.0 adds beyond v0.2.1

All of the following are in v0.3.0 and the `0.3.0-r1` packages, and not in
v0.2.1 or the `0.2.1-r4` packages:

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
[Mobile Session Continuity](Mobile-Session-Continuity). Being in the release is
not field validation: same-path liveness recovery has field evidence only from
a road run with an earlier development build, path migration is validated only
by the project's tests, including end-to-end tests over a simulated network,
and has not yet been observed in a field run, and the earlier OpenWrt
end-to-end run predates `0.3.0-r1` (see the
[evidence boundary](Mobile-Session-Continuity#evidence-boundary)).

## UDPSEC compatibility matrix

| Endpoint A | Endpoint B | Expected UDPSEC compatibility |
| --- | --- | --- |
| v0.3.0 source or `0.3.0-r1` package | v0.3.0 source or `0.3.0-r1` package | **Compatible** — same release line |
| v0.2.1 source or `0.2.1-r4` package | v0.2.1 source or `0.2.1-r4` package | **Compatible** — same release line |
| v0.2.1 source or `0.2.1-r4` package | v0.3.0 source or `0.3.0-r1` package | **Not interoperable** |
| `main` development snapshot from before v0.3.0 | v0.3.0 source or `0.3.0-r1` package | **Not promised to interoperate** — see the notes |
| v0.1.0 | Any later release | **Not interoperable** — v0.2.0 replaced the handshake |

Notes:

- There is no compatibility mode, negotiation, or automatic downgrade. A
  mismatched pair simply never completes a session, and matching ports alone
  do not make it work.
- "Current `main`" is not a release. Source snapshots from different points in
  development are not promised to interoperate with each other or with a
  release. UDPSECv2 changed during development after v0.2.1: snapshots whose
  DATA framing predates key-epoch refresh also announce version `2` and get a
  handshake reply, but never confirm a session
  (`No session confirmation from server.`).
- The OpenWrt `aismixer` and `nmea_sproxy` packages require the identical
  `aismixer-common` revision. That keeps the packages on one device
  consistent; it does not coordinate versions between a mixer and its
  stations.
- Compatibility of the next release will be fixed only when that release is
  tagged.
- Explicit plain UDP relations carry bare NMEA sentences and are not affected
  by the UDPSEC wire format, but they have none of UDPSEC's protection.

## Mixed deployments

A common trap is a mixer and its stations on different release lines: for
example a Debian or Raspberry Pi mixer on v0.3.0 with OpenWrt stations still on
`0.2.1-r4`, an OpenWrt device upgraded from the feed while its peer stays on
v0.2.1, or the reverse. Those UDPSEC relations do not work. Choose one of:

1. **Run every UDPSEC endpoint on v0.3.0.** Use the OpenWrt `0.3.0-r1`
   packages, with firewall rules or network isolation in place before
   installing (see [OpenWrt Deployment](OpenWrt-Deployment)), and install
   `aismixer` and `nmea_sproxy` on Debian-family hosts from the `v0.3.0` tag.
2. **Keep, or roll back, the whole relation on v0.2.1.** Install any
   Debian-family endpoint from the `v0.2.1` tag of the repository. The feed
   indexes list only `0.3.0-r1`, so an OpenWrt endpoint stays on `0.2.1-r4`
   only while none of its AISMixer packages is upgraded (on a device installed
   from the feed, even a global `apk upgrade` now installs `0.3.0-r1`), or
   returns to it from signed `0.2.1-r4` package files that `apk verify`
   reports as `OK` (see
   [OpenWrt Deployment](OpenWrt-Deployment#rollback)).
3. **Use explicit plain UDP only inside a trusted boundary** such as a
   controlled LAN or VPN, accepting that it provides no UDPSEC
   authentication, encryption, replay protection, or liveness.

UDPSEC peers on different release lines cannot communicate; a coordinated upgrade or rollback is not atomic across devices and can temporarily leave affected relations unavailable. Plan one maintenance
window and upgrade, or roll back, the mixer and every station of the affected
relations together. Keep the existing identity keys, trusted mixer keys, and
authorization entries; they remain valid on both lines. Afterwards:

- restart every service that should run and stop any that should stay
  stopped: the Debian `aismixer` updater restarts the mixer even if it was
  stopped, the Debian `nmea_sproxy` updater restarts no proxy, and the OpenWrt
  upgrade and rollback hooks only run each service's `start` action, so a
  stopped service starts and a running one may keep the old code;
- check that every station's UDPSEC destination port equals the mixer's
  `sec_inputs` `listen_port`: v0.3.0 seeds use 17779 on both ends, earlier
  seeds used 19999 on the mixer and 17777 on stations, and existing
  configuration may keep those ports; and
- confirm `Mutual ECDHE session confirmed.` on each station.

On OpenWrt, update each device with one `apk` command that names
`aismixer-common` and only the AISMixer services installed on that device; see
[OpenWrt Deployment](OpenWrt-Deployment#updates-rollback-and-removal).

## Behaviour differences between the release lines

| Behaviour | v0.2.1 / `0.2.1-r4` | v0.3.0 / `0.3.0-r1` |
| --- | --- | --- |
| Active session identity | Listener plus the station's exact public address and port | Listener plus mixer-issued session locator |
| One unanswered keepalive | Session ends at the next keepalive deadline (about 60 s with defaults); immediate fresh handshake | Same ping retransmitted; session ends only after `peer_timeout` without authenticated evidence |
| Local send error such as "Network is unreachable" | Ends the session | Tolerated inside the liveness bound |
| Public address or port change | Old session is lost; fresh handshake | Authenticated path migration keeps a live session after a return-routability proof (test-validated; not yet observed in a field run) |
| `session_refresh_interval` above zero | Periodic fresh handshake (new session) | In-session key-epoch refresh (same session) |
| Seeded UDPSEC port | 19999 on the mixer, 17777 on stations | 17779 on both ends |
| Local control protocol used by `aismixerctl` | Version `1` | Version `2`; use the `aismixerctl` from the same release |
| Encrypted best-effort close, no plaintext `NOSESSION` | Yes | Yes |
| DATA nonces retained for the whole key epoch | Yes | Yes |

Routing, TAG handling, and deduplication behave the same on both lines for
operators. v0.3.0 additionally ties UDPSEC multipart reassembly to the session
rather than to the station's address, refuses a UDPSEC frame that waited more
than 20 seconds before processing, gives inputs without an `id`
address-independent statistics selectors such as `udp-ingress:0`, and prints
network endpoints in log and status lines in a new format; the
[changelog](https://github.com/iliyan85/aismixer/blob/main/CHANGELOG.md) lists
every operator-visible change.

## Checking what you run

- OpenWrt: `apk list -I | grep -E '^(aismixer|nmea_sproxy)'` shows the
  installed package revision. A running service may still use the previous
  revision's code until it is restarted, because the package hooks only run
  `start`.
- Source installations: in the checkout the runtime was installed from,
  `git describe --tags` prints `v0.3.0` for the tagged release and a longer
  string such as `v0.3.0-<n>-g<commit>` for a later `main` snapshot; `v0.2.1`
  marks the previous release, and `v0.2.1-<n>-g<commit>` a development
  snapshot from before v0.3.0.
- On a UDPSEC station, the v0.3.0 `Runtime:` line shows an 8-hex `session=`
  label plus `epoch=`, `peer=`, `observed=`, and `path_gen=`; the v0.2.1 line
  shows only `session=up` or `session=down`.

## When the next release is tagged

`0.3.0-r1` is built from the v0.3.0 tag's commit: it is a package revision of
the v0.3.0 source, not a new source release. Earlier package lines were not
always built from a release commit: `0.2.1-r1` came from a pre-release
revision, and only `0.2.1-r2` through `0.2.1-r4` run the v0.2.1 release code.
When the next release is tagged, the recipe is repinned to that release's
commit, the package feeds are rebuilt, and this page, [Home](Home), and
[OpenWrt Deployment](OpenWrt-Deployment) are updated with the new version and
package revision.

## Related pages

- [UDPSECv2 Secure Transport](UDPSECv2)
- [OpenWrt Deployment](OpenWrt-Deployment)
- [Installation and Operations](Installation-and-Operations)
- [Testing and Compatibility](Testing-and-Compatibility)
- [Changelog](https://github.com/iliyan85/aismixer/blob/main/CHANGELOG.md)
