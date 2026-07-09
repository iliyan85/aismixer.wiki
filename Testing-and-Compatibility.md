# Testing and Compatibility

The primary test command in the main repository is:

```bash
python -m pytest
```

Do not hardcode a test count in documentation or release notes; the suite changes over time.

## Tested Areas

The current test suite covers:

- multipart assembly;
- TAG handling;
- metadata writer and cleaner behavior;
- UDPSEC helpers and session behavior;
- source and target identity helpers;
- routing-table compilation;
- logical zone set operations;
- global and target-scoped deduplication;
- routing snapshots and generations;
- runtime routing integration;
- control service behavior;
- versioned JSON protocol;
- Unix transport and client;
- `aismixerctl`;
- endpoint ACLs and source binding;
- AISMixer lifecycle scripts;
- `nmea_sproxy` service layout, serial input, output adapters, and lifecycle scripts.

## Platform Behavior

The core service and pure tests are developed on Windows and POSIX environments.

Unix-domain control sockets require POSIX support. Unix listener integration tests skip cleanly on unsupported Windows asyncio environments; skipped Unix tests are not failures.

Production control-socket verification should be performed on Linux, WSL, Raspberry Pi OS, or another POSIX environment with asyncio Unix-socket support.

## Compatibility Notes

`nmea_sproxy` serial input supports Linux-style serial paths and Windows COM names in manual mode. The systemd installer is Linux-oriented.

Direct AISMixer runtime tests cover `!AIVDM` and `!AIVDO` forwarding, including single-fragment `!AIVDO`, multipart `!AIVDO`, and routing-mode `!AIVDO`. `nmea_sproxy` tests also confirm extraction of both sentence types.

## Documentation Checks

For wiki or Markdown-only changes, run:

```bash
git diff --check
```

For Python changes in the main repository, use the main repository test suite and any focused syntax or YAML checks relevant to the change.
