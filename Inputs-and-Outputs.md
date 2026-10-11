# Inputs and Outputs

This page covers direct `aismixer` adapters. Station-side `nmea_sproxy` input and
output relations are documented on
[Secure UDP and nmea_sproxy](Secure-UDP-and-nmea-sproxy).

```text
one local UDP or serial input
    -> one nmea_sproxy process
    -> one configured UDPSEC or explicitly trusted plain UDP output
```

The main `aismixer` process does not read serial ports directly. `nmea_sproxy`
does not combine local inputs or fan one relation out to several destinations.
Plain UDP output is a separate, explicit choice for a controlled LAN, VPN, or
equivalent trusted boundary; it does not inherit UDPSEC protection.

## Direct Inputs

`aismixer` directly accepts:

- plain UDP over IPv4;
- plain UDP over IPv6;
- authenticated UDPSEC station input.

Direct processing accepts `VDM` and `VDO` sentences such as `!AIVDM` and
`!AIVDO` from UDP and UDPSEC listeners, for the AIS talkers `AI`, `AB`, `AD`,
`AN`, `AR`, `AS`, `AT`, `AX`, and `BS`.

Each configured UDP or UDPSEC listener can have an input-level `allow_from` ACL. See [Network Endpoint Controls](Network-Endpoint-Controls).

Each receive reads one complete datagram; ordinary IPv4 and IPv6 datagrams are
not truncated at the application boundary. A recoverable per-peer
`ConnectionResetError` or `ConnectionRefusedError` on receive (typically a
delayed ICMP signal) is logged and ignored, and the listener keeps running.

Built-in UDP and UDPSEC inputs enqueue immutable `IngressFrame` objects. The
UDPSEC path first authenticates the ephemeral ECDHE exchange, confirms and
promotes pending state, then authenticates and decrypts secure DATA. Only a
validated NMEA message from a live session reaches frame construction. The two
producers preserve their established text behavior explicitly rather than
guessing text provenance from payload bytes. See
[Data Representation, Processor, and Runtime Boundary](Data-Representation-and-Processing-Boundary)
for the common processing path.

## Plain UDP Input

```yaml
udp_inputs:
  - id: roof_receiver
    listen_ip: "0.0.0.0"
    listen_port: 17778
    allow_from:
      - 192.0.2.15
      - 198.51.100.0/24
```

The canonical plain UDP `source_id` is selected in this order:

1. `udp:<input-id>` when `udp_inputs[].id` is configured and non-empty;
2. `udp:<mapped-alias>` when `udp_alias_map_file` maps the remote IP;
3. `udp:<remote-ip>` as fallback.

The input ID or alias may also be used as emitted TAG `s` metadata when the global `station_id` is empty, but routing uses `source_id`, not TAG `s`.

The UDP producer preserves the historical normalization order:

```python
data.decode("utf-8", errors="ignore").strip()
```

It encodes that normalized text back to UTF-8 as the frame payload. Python
Unicode whitespace stripping is therefore compatibility behavior, and a
datagram normalized to an empty string still produces an accepted empty frame.
The frame records `PayloadTextMode.UTF8_IGNORE`. This producer performs decoding
and re-encoding; it is not a zero-copy path.

## UDPSEC Input

```yaml
sec_inputs:
  - id: secure_listener_alias
    listen_ip: "::"
    listen_port: 17779
    allow_from:
      - 2001:db8:42::/64
      - 203.0.113.44
```

UDPSEC `source_id` comes from the authenticated station identity:

```text
udpsec:<authenticated-station-id>
```

`sec_inputs[].id` is listener or TAG-alias metadata. It does not replace the authenticated routing identity.

An established UDPSEC session is identified by its mixer-issued session
locator, not by the station's address; the address is only the session's
current path, which can move through authenticated path migration, but only
to an address that the listener's `allow_from`, if set, admits (see
[Network Endpoint Controls](Network-Endpoint-Controls#addresses-and-udpsec-sessions)).
Long-term station and `aismixer` P-256 identity keys authenticate fresh
ephemeral keys; independent C2S and S2C keys protect DATA and encrypted control
traffic. UDPSEC
frames use the session's assembly namespace as their multipart assembler
identity, so reassembly follows the session rather than the address. See
[UDPSECv2 Secure Transport](UDPSECv2).

Accepted UDPSEC NMEA text is not stripped. The producer converts it with
built-in `str.encode(..., errors="surrogatepass")`, records the explicit
`PayloadTextMode.UTF8_SURROGATEPASS` text mode, and stores the resulting bytes
in an `IngressFrame`. Non-string secure payload values do not produce queue
items.

## Output

`aismixer` output is UDP forwarding.

```yaml
forwarders:
  - id: aishub
    host: 192.0.2.20
    port: 10110
    source_ip: 192.0.2.15

  - host: 127.0.0.1
    port: 19000
```

Named forwarders create operator-facing routing target names:

```text
udp:<forwarder-id>
```

Unnamed forwarders are valid in legacy broadcast mode but cannot be route targets.

Internally, `Forwarder` assigns every configured destination an immutable,
dense zero-based numeric egress ID, including unnamed destinations. These
numeric IDs are process-local implementation details; configuration, runtime
control, status, and route definitions continue to use target-name strings.

`forwarders[].source_ip` optionally binds the outbound UDP socket to a literal local IPv4 or IPv6 address. When omitted, the operating system selects the source address. The source port remains automatically selected.

Only UDP egress is currently implemented.

The Python assembler still materializes sentence strings, but
`core.output_builder.build_output_bytes()` is the sole production output
builder. It delegates TAG formatting to the canonical meta writer, appends
exactly one CRLF, and performs exactly one UTF-8 encoding for each emitted NMEA
sentence. Each `ProcessorOutput.message` is the resulting exact immutable
`bytes` object.

`DataPlaneProcessor.process()` returns an ordered `OutputBatch`. Multipart
fragments remain separate `ProcessorOutput` payloads and are never
concatenated into one network payload. Production egress dispatches outputs
and each output's numeric targets sequentially through
`Forwarder.send_to_ids()`. `Forwarder` receives bytes without encoding or
normalizing them, and reuses the same bytes object for every selected
destination. Named `send_to()` and broadcast `send()` remain compatibility
APIs, not the production orchestration path.

See [Architecture Overview](Architecture), [Security Model](Security-Model), and [Operational Boundaries](Known-Limitations) for identity, state, and adapter limits.
