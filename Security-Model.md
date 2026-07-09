# Security Model

AISMixer defines security boundaries for selected transport and control surfaces. It does not validate the real-world truth of AIS payloads.

## Plain UDP

Plain UDP ingress has no built-in station authentication or encryption.

Configured UDP input IDs, UDP alias maps, source IP addresses, and `allow_from` ACLs are routing and filtering inputs. They are not cryptographic identities.

Plain UDP output from `nmea_sproxy` is explicitly configured trusted-network behavior. It provides no UDPSEC authentication, encryption, replay protection, or liveness protocol.

## UDPSEC

UDPSEC authenticates configured station keys and protects transport integrity and confidentiality with authenticated encryption. It carries encrypted AIS payloads and encrypted liveness messages between `nmea_sproxy` and AISMixer.

UDPSEC authenticates the station transport, not the vessel or radio-origin truth of each AIS message. It does not detect AIS spoofing.

See [Secure UDP and nmea_sproxy](Secure-UDP-and-nmea-sproxy).

## Identity And Routing

Internal routing uses `source_id`, not ingress TAG `s`.

For UDPSEC, `source_id` comes from the authenticated station identity, for example `udpsec:rPiAIS002`. For plain UDP, source identity comes from configured input ID, alias map, or remote IP fallback.

Ingress TAG `s` is metadata. It must not be treated as authenticated routing identity.

## Unix Control Socket

The Unix control socket is local and opt-in. Authorization currently depends on filesystem ownership, group, and mode on the socket path and parent directory.

There are no application-level authentication tokens. A client that can access the socket can request status and routing-state changes.

Generation checks are concurrency controls, not user authentication.

## Configuration And Keys

Station private keys must remain private on stations. AISMixer stores authorized station public keys, not station private keys.

Deployment-specific configs, authorized keys, station private keys, and server private keys should use restrictive filesystem permissions. Never commit private keys or real deployment secrets.

## Explicit Non-Goals

- AIS spoof detection.
- Vessel identity validation.
- Payload-signature validation.
- Application-level control authentication.
- Remote HTTP/TCP control.
- Tamper-proof audit logging.
- Distributed routing consensus.
