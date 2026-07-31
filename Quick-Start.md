# Quick Start

This page shows the two current AISMixer workflows: running from a repository checkout and running the installed systemd service. Docker installation is not current project functionality and is not documented here.

## Repository Mode

From the main AISMixer repository:

```bash
python3 aismixer.py
```

AISMixer loads `/etc/aismixer/config.yaml` when it exists. Otherwise it loads `config.yaml` from the current working directory.

Both repository and installed workflows process direct `!AIVDM` and `!AIVDO` input in this order:

```text
accepted IngressFrame (direct or adapted from a legacy IngressEvent)
    -> one routing snapshot; match_target_ids(frame.source_id) only when active
    -> one immutable target-only ProcessingSnapshot
    -> bytes-native scanning and ParsedSentence metadata
    -> multipart assembly through feed_parsed_outcome() and metadata selection
    -> deduplication
    -> one ordered OutputBatch of exact immutable output bytes
    -> sequential numeric UDP egress through send_to_ids()
```

The Python assembler still materializes and stores sentence strings, but each
fully formatted emitted sentence is encoded once as exact immutable bytes.
Operator configuration and control continue to use named string targets;
dense numeric egress IDs remain process-local. See
[Data Representation, Processor, and Runtime Boundary](Data-Representation-and-Processing-Boundary)
for the detailed representation boundaries.

See the [Behavioural Contract](Behavioural-Contract) for exact processing semantics.

## Installed Mode

Install the repository-managed service and global CLI wrapper:

```bash
./install.sh
```

Then start and inspect the service:

```bash
systemctl start aismixer
systemctl status aismixer
```

The lifecycle scripts are privilege-aware:

- root runs privileged lifecycle operations directly;
- a non-root user uses `sudo` when it is available;
- a non-root user without `sudo` receives an early error.

Installation enables `aismixer.service` but does not automatically start AISMixer. Existing `/etc/aismixer` configuration, UDP alias maps, authorized station keys, and server keys are preserved. The update script refreshes installed runtime files and restarts AISMixer. The uninstall script removes installed runtime files and the service but preserves `/etc/aismixer` by default. Use:

```bash
./uninstall.sh --purge-config
```

only when configuration and keys should also be removed.

## Secure Station Deployment

UDPSEC is a coordinated endpoint deployment. The current AISMixer secure
listener and current `nmea_sproxy` use authenticated ephemeral P-256 ECDHE and
are intentionally not interoperable with the former handshake. There is no
handshake compatibility selector or automatic downgrade. Update both endpoints
from the same current source before expecting secure traffic to resume.

For an existing installation:

```bash
# On the AISMixer host, from the repository root:
sudo ./update.sh

# On the station host, from the matching repository checkout:
sudo ./nmea_sproxy/update.sh
sudo systemctl restart nmea_sproxy
```

The AISMixer update script restarts AISMixer. The proxy update script installs
the current shared UDPSEC modules but deliberately does not restart singleton
or template instances; restart each deployed proxy instance after both sides
are ready.

Keep the existing out-of-band identity and trust setup:

- AISMixer retains its server key under `/etc/aismixer/keys/` and authorized
  station public keys in `/etc/aismixer/authorized_keys.yaml`.
- Each station retains `station_private.pem` and `station_public.pem` under
  `/etc/nmea_sproxy/keys/`, plus the trusted AISMixer public key as
  `aismixer_public.pem`.
- The `authorized_clients[].name` on AISMixer must match the proxy
  `station_id`.

No identity-key rotation is required by the handshake cutover. Long-term
identity keys authenticate fresh ephemeral keys; they are not ECDHE
key-agreement inputs. A valid ServerHello creates candidate key material, but
does not by itself establish the client session. Establishment finishes only
after the encrypted sequence-zero ping/pong confirmation.

For configuration examples, first installation, and troubleshooting, see
[Secure UDP and nmea_sproxy](Secure-UDP-and-nmea-sproxy).

## Minimal Legacy Broadcast Config

Without a top-level `routing:` section, AISMixer uses legacy broadcast mode: global deduplication and forwarding to every configured UDP forwarder.

```yaml
station_id: mixstation_1

udp_inputs:
  - id: roof_receiver
    listen_ip: "0.0.0.0"
    listen_port: 17778

forwarders:
  - host: 203.0.113.10
    port: 5000
  - host: 127.0.0.1
    port: 19000
```

Add `routing:` only when you want [Routing Engine](Routing-Engine) behavior.
