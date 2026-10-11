# Network Endpoint Controls

`aismixer` and `nmea_sproxy` both expose small network-boundary controls. These controls complement firewall and routing policy; they do not replace it.

## `aismixer` Ingress ACLs

`aismixer` supports input-level allow-lists on both direct UDP and UDPSEC listeners:

```yaml
udp_inputs:
  - id: roof_receiver
    listen_ip: "0.0.0.0"
    listen_port: 17778
    allow_from:
      - 192.0.2.15
      - 198.51.100.0/24

sec_inputs:
  - id: secure_stations
    listen_ip: "::"
    listen_port: 17779
    allow_from:
      - 2001:db8:42::/64
      - 203.0.113.44
```

Semantics:

- omitted `allow_from` means no application-level ACL;
- `allow_from: []` denies all packets;
- entries must be literal IP addresses or CIDR networks;
- hostnames are rejected;
- malformed entries fail startup validation;
- `allow_from: null` is invalid;
- IPv4-mapped IPv6 peers are normalized before matching.

## `aismixer` Egress Source Binding

```yaml
forwarders:
  - id: aishub
    host: feed.example.net
    port: 10110
    source_ip: 192.0.2.15
```

Semantics:

- omitted `source_ip` means the operating system selects the source address;
- `source_ip` must be a literal IPv4 or IPv6 address;
- hostnames and CIDR values are rejected;
- `source_ip: null` is invalid;
- the source port remains automatically selected;
- `source_ip` selects the socket address family;
- destination hostname resolution is constrained to that family;
- literal destination addresses must match that family.

`source_ip` does not select an interface, select a routing table, apply a socket mark, or implement SDN behavior.

## nmea_sproxy Local Ingress

A UDP input mapping supports `allow_from`:

```yaml
input:
  type: udp
  listen_ip: "::"
  listen_port: 50000
  allow_from:
    - 2001:db8:42::15
    - 198.51.100.0/24
```

The semantics match `aismixer` ingress ACLs: omitted means unrestricted, empty list denies all, entries must be literal IP addresses or CIDR networks, and malformed entries fail startup validation. Serial input has no `allow_from`.

The older top-level form (`listen_ip`, `listen_port`, and `allow_from` without
an `input:` mapping) is still accepted but prints a deprecation notice; an
explicit `input:` mapping never borrows those top-level values.

## nmea_sproxy Egress Source Binding

Explicit output mappings use `output.source_ip` for either UDPSEC or plain UDP:

```yaml
output:
  type: udpsec
  host: mixer.example.net
  port: 17779
  source_ip: 192.0.2.20
```

The same source-binding semantics apply: omitted lets the OS choose, the value must be a literal IP address, the source port is automatic, and hostname resolution is constrained to the selected family. Without `source_ip`, an IPv6 literal destination selects IPv6 and every other destination, including a hostname, resolves as IPv4. The destination is resolved once at startup and pinned for the process lifetime.

The deprecated top-level UDPSEC form (`remote_host`, `remote_port`, and
`source_ip` without an `output:` mapping) is still accepted with a deprecation
notice. If it omits `remote_port`, the built-in default applies: `17779` in
v0.3.0 but `19999` in v0.2.1, so an upgrade or rollback changes the destination
port without any file change; check it against the mixer's `sec_inputs`
`listen_port`.

## Addresses and UDPSEC sessions

The station's source address is not its UDPSEC identity. A pending handshake
candidate is tied to the listener and the exact peer address until it is
confirmed; an established session is identified by its mixer-issued session
locator, and its address is only the current path. When a live session's
packets arrive from a new address, the mixer migrates the session there only
after an authenticated return-routability proof (see
[Mobile Session Continuity](Mobile-Session-Continuity)). The v0.2.1 line and
the `0.2.1-r4` packages instead tie active sessions to the exact address, so
any address change there needs a new handshake.

Handshake replay protection is keyed by the authenticated ClientHello digest
and signature; the peer network address is deliberately not part of it.

On a secure listener, `allow_from` is checked before any cryptographic work or
state change, including migration. A mobile station whose new public address
is outside `sec_inputs[].allow_from` can neither migrate there nor complete a
new handshake from it.

Allow-lists and source binding are network policy, not cryptographic identity.
They complement UDPSEC authentication and operating-system firewall policy;
they replace neither. See [Security Model](Security-Model) and
[Operational Boundaries](Known-Limitations).
