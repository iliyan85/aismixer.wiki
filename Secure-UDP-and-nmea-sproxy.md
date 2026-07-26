# Secure UDP and nmea_sproxy

UDPSEC is AISMixer's authenticated encrypted UDP transport for
station-to-mixer traffic. It is an AISMixer project protocol, not an external
standard.

`nmea_sproxy` is the station-side network proxy. One process represents exactly
one relation:

```text
one local input (UDP or serial) -> one network output (UDPSEC or UDP)
```

Run separate processes or systemd template instances for separate local inputs
or destinations. A process does not combine inputs or fan out to several
outputs.

`nmea_sproxy` scans supported local input for literal `!AIVDM` and `!AIVDO`
sentences and forwards each extracted sentence separately. It forwards the NMEA
sentence text beginning with `!`; a preceding TAG block and other surrounding
input text are not preserved. The proxy does not construct output TAG metadata.
AISMixer owns later multipart assembly, deduplication, TAG output, routing, and
fan-out.

For exact server-side replay, session, nonce, clock, cleanup, and statistics
semantics, see [UDPSEC Security and State](Security-Model).

## Implemented Relation Modes

Current local input modes:

- legacy local UDP input with `listen_ip` and `listen_port`;
- physical serial or USB virtual COM input with `input.type: serial`.

Current output modes:

- UDPSEC output, using legacy `remote_host`/`remote_port` or explicit `output.type: udpsec`;
- explicitly configured plain UDP output with `output.type: udp` for trusted LAN or VPN environments.

Plain UDP output is explicit compatibility behavior. It has no UDPSEC authentication, encryption, replay protection, or liveness protocol.

Anything accepted from the local UDP listener or serial device is forwarded
under the configured proxy `station_id` when UDPSEC is used. Local receiver
access and `allow_from` filtering are therefore inside the station-side trust
boundary; they do not create another cryptographic identity.

## UDPSEC Behavior

UDPSEC provides:

- ECDSA P-256 station authentication;
- AISMixer public-key verification by the station;
- session-key derivation from ECDH and both handshake signatures;
- AES-GCM authenticated encryption for data packets;
- encrypted ping/pong liveness;
- peer timeout and reconnect;
- optional session refresh;
- `NOSESSION` reconnect hints;
- remote address and port pinning.

`NOSESSION` is an unauthenticated reconnect hint, accepted only from the configured remote address and port.

A source-IP or source-port change requires a new handshake. UDP remains an unreliable transport, so packet loss is still possible.

UDPSEC protects packets in transit. It does not prove the semantic truth or physical origin of AIS data.

The current key exchange uses the configured station and server keys. This page
does not claim ephemeral ECDH, forward secrecy, HKDF, or indefinite replay
memory. Replay protection on the server is bounded by the exact TTL and capacity
rules documented in [UDPSEC Security and State](Security-Model).

## Campaign C Ingress Boundary

After the established UDPSEC checks accept an NMEA message, its payload text
becomes an immutable `IngressFrame`. Secure text is not stripped. It is
converted with built-in `str.encode(..., errors="surrogatepass")`, and its frame
records explicit `PayloadTextMode.UTF8_SURROGATEPASS` text provenance.

An NMEA message with a required `payload` key whose value is not a string does
not produce a frame or queue item. The accepted data nonce is retained and the
session activity is processed before frame construction is attempted; this
no-frame case does not terminate the listener, and later valid packets continue
normally. These representation details do not alter the handshake,
cryptographic, replay, or session-lifecycle rules described elsewhere on this
page and in [UDPSEC Security and State](Security-Model).

See
[Data Representation, Processor, and Runtime Boundary](Data-Representation-and-Processing-Boundary)
for the shared post-ingress pipeline.

## Session And Recovery Defaults

The station-side defaults are:

| Setting | Default | Effect |
| --- | ---: | --- |
| `keepalive_interval` | 30 seconds | Send an authenticated encrypted ping |
| `peer_timeout` | 90 seconds | End the local session if a matching authenticated pong is not received |
| `session_refresh_interval` | `0` | Disable planned periodic re-handshake |
| `reconnect_delay` | 5 seconds | Wait after handshake, socket, peer-timeout, or `NOSESSION` failure |

A planned refresh, when configured, re-handshakes immediately. The server's
separate secure-session inactivity TTL is 300 seconds. The proxy's peer timeout
does not make UDP reliable or guarantee delivery of every AIS sentence.

The server associates a session with the observed client source address and
port. NAT rebinding, a network change, or a new source port therefore requires a
new handshake; session migration is not implemented.

## Configuration Resolution

`nmea_sproxy` selects configuration in this order:

1. `--config PATH`;
2. `NMEA_SPROXY_CONFIG`;
3. `/etc/nmea_sproxy/config.yaml`;
4. `config.yaml` next to `nmea_sproxy.py`;
5. built-in defaults.

An explicitly selected `--config` or `NMEA_SPROXY_CONFIG` path must exist.

Relative `station_private_key`, `remote_public_key`, and legacy `aismixer_public_key` paths are resolved relative to the selected config file.

## Key Paths

Standard installed station key paths:

```text
/etc/nmea_sproxy/keys/station_private.pem
/etc/nmea_sproxy/keys/station_public.pem
/etc/nmea_sproxy/keys/aismixer_public.pem
```

`station_private.pem` stays on the station. AISMixer stores authorized station public keys, normally in `/etc/aismixer/authorized_keys.yaml`. The station stores the trusted AISMixer public key so it can verify the server handshake.

Plain UDP output does not load or require the UDPSEC station private key or AISMixer public key.

Trust material is not exchanged automatically. The station public-key value
must be added under the matching `station_id` in AISMixer's
`authorized_keys.yaml`, and the trusted AISMixer public key must be copied to the
station.

## Local Input Examples

Legacy UDP input:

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
  port: /dev/serial/by-id/usb-SRT_Marine_Technology_Ltd._AIS_Virtual_COM_Port_<device-id>-if00
  baudrate: 38400
  bytesize: 8
  parity: N
  stopbits: 1
  read_timeout: 1.0
  reconnect_delay: 5
  max_line_bytes: 4096
```

Windows serial port strings such as `COM4` are also accepted in manual mode.

## Output Examples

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

## Deployment

Installed singleton layout:

```text
/etc/nmea_sproxy/config.yaml
/etc/systemd/system/nmea_sproxy.service
```

Template instance configs live under:

```text
/etc/nmea_sproxy/instances/<operator-name>.yaml
/etc/systemd/system/nmea_sproxy@.service
```

The installer creates the config, instance, key, runtime, and unit layout, preserves existing configs and keys, enables only the singleton service, and starts no services automatically.

The update script refreshes runtime and unit files but does not modify `/etc/nmea_sproxy` configs or keys and does not restart singleton or template instances automatically.

The uninstall script preserves `/etc/nmea_sproxy` by default. Use `--purge-config` only when operator configs and keys should also be removed.

The current singleton and template units do not set `User=`, `Group=`, or
`DynamicUser=`. As system services they therefore run with systemd's default
root identity. A future dedicated account would also need read access to the
private key and, for serial input, permission to open the configured device.

## Non-Goals

`nmea_sproxy` does not:

- combine several local inputs in one process;
- fan out one relation to multiple destinations;
- assemble multipart AIS;
- deduplicate logical messages;
- select AISMixer routes;
- preserve incoming TAG blocks;
- construct or rewrite AISMixer output TAG metadata;
- provide storage, analytics, or reliable delivery.

AISMixer performs assembly, deduplication, TAG output, and routing after
ingress.

## Further Documentation

- [UDPSEC Security and State](Security-Model)
- [Network Endpoint Controls](Network-Endpoint-Controls)
- [AISMixer security policy](https://github.com/iliyan85/aismixer/blob/main/SECURITY.md)
- [Behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md)
- [Full `nmea_sproxy` operator guide](https://github.com/iliyan85/aismixer/blob/main/nmea_sproxy/README.md)
- [Legacy UDPSEC and `nmea_sproxy` page](UDPSEC-and-nmea_sproxy)
