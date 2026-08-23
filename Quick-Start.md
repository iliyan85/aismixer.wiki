# Quick Start

This page shows the repository-checkout and conventional-Linux systemd
workflows. Signed OpenWrt 25.12 APK/procd packages are published for `x86_64`
and `mips_24kc`; use [OpenWrt Deployment](OpenWrt-Deployment) for repository
installation, architecture selection, storage and extroot planning, serial
drivers, and troubleshooting. Docker installation is not current project
functionality and is not documented here.

## Repository Mode

From the main AISMixer repository:

```bash
python3 aismixer.py
```

The `aismixer` service loads `/etc/aismixer/config.yaml` when it exists. Otherwise it loads `config.yaml` from the current working directory.

Both repository and installed workflows process direct `!AIVDM` and `!AIVDO` input in this order:

```text
UDP / UDPSEC producers
    -> private bounded ingress queues (1024 items per input)
    -> fan-in compatibility adaptation
    -> bounded processing admission (1024 items)
    -> capacity permit, then routing snapshot and target match
    -> ProcessingWorkItem(IngressFrame, ProcessingSnapshot)
    -> bytes-native scanning and ParsedSentence metadata
    -> multipart assembly through feed_parsed_outcome() and metadata selection
    -> deduplication
    -> one ordered OutputBatch of exact immutable output bytes
       -> empty: local completion
       -> non-empty: bounded egress handoff (1 batch)
          -> sequential numeric UDP egress through send_to_ids()
          -> awaited local batch completion
```

A frame waiting for processing capacity has no bound routing state and can see
a later routing replacement. An admitted work item keeps its bound snapshot.
Full `aismixer` runtime stages wait and apply backpressure; this neither makes
UDP reliable nor replays queued work after fail-fast termination.

The Python assembler still materializes and stores sentence strings, but each
fully formatted emitted sentence is encoded once as exact immutable bytes.
Operator configuration and control continue to use named string targets;
dense numeric egress IDs remain process-local. See
[Data Representation, Processor, and Runtime Boundary](Data-Representation-and-Processing-Boundary)
for the detailed representation boundaries.

See the canonical
[behavioural contract](https://github.com/iliyan85/aismixer/blob/main/BEHAVIORAL_CONTRACT.md)
for exact processing semantics.

## Installed Mode

Install the repository-managed service and global CLI wrapper:

```bash
bash ./install.sh
```

Then start and inspect the service:

```bash
sudo systemctl start aismixer
sudo systemctl status aismixer
```

The lifecycle scripts are privilege-aware:

- root runs privileged lifecycle operations directly;
- a non-root user uses `sudo` when it is available;
- a non-root user without `sudo` receives an early error.

Installation enables `aismixer.service` but does not automatically start the `aismixer` service. Existing `/etc/aismixer` configuration, UDP alias maps, authorized station keys, and server keys are preserved. The update script refreshes installed runtime files and restarts the `aismixer` service. The uninstall script removes installed runtime files and the service but preserves `/etc/aismixer` by default. Use:

```bash
bash ./uninstall.sh --purge-config
```

only when configuration and keys should also be removed.

## Secure Station Deployment

UDPSEC is a coordinated endpoint deployment. The v0.2.0 `aismixer` secure
listener and `nmea_sproxy` use authenticated ephemeral P-256 ECDHE and are not
wire-compatible with the v0.1.0 handshake. There is no compatibility selector
or automatic downgrade. Update both endpoints from the same v0.2.0-era source
before expecting secure traffic to resume.

For an existing installation:

```bash
# On the aismixer host, from the repository root:
bash ./update.sh

# On the station host, from the matching repository checkout:
bash ./nmea_sproxy/update.sh
sudo systemctl restart nmea_sproxy
```

The `aismixer` update script restarts the `aismixer` service. The proxy update
script installs the current shared runtime modules and reloads systemd, but
deliberately does not restart singleton, template, or manually run proxy
processes; restart each deployed proxy after both sides are ready.

Keep the existing out-of-band identity and trust setup:

- `aismixer` retains its server key under `/etc/aismixer/keys/` and authorized
  station public keys in `/etc/aismixer/authorized_keys.yaml`.
- Each station retains `station_private.pem` and `station_public.pem` under
  `/etc/nmea_sproxy/keys/`, plus the trusted `aismixer` public key as
  `aismixer_public.pem`.
- The `authorized_clients[].name` on `aismixer` must match the proxy
  `station_id`.

No identity-key rotation is required by the handshake cutover. Long-term
identity keys authenticate fresh ephemeral keys; they are not ECDHE
key-agreement inputs. A valid ServerHello creates candidate key material, but
does not by itself establish the client session. Establishment finishes only
after the encrypted sequence-zero ping/pong confirmation.

For configuration examples, first installation, and troubleshooting, see
[Secure UDP and nmea_sproxy](Secure-UDP-and-nmea-sproxy).

## Minimal Legacy Broadcast Config

Without a top-level `routing:` section, `aismixer` uses legacy broadcast mode: global deduplication and forwarding to every configured UDP forwarder.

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
