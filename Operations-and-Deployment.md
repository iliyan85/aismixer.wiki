# Operations and Deployment

This older page is retained for wiki history and inbound links.

Current operations documentation lives in:

- [Quick Start](Quick-Start)
- [Installation and Operations](Installation-and-Operations)
- [OpenWrt Deployment](OpenWrt-Deployment)
- [Troubleshooting](Troubleshooting)
- [Release and Compatibility](Release-and-Compatibility)
- [Runtime Routing Control](Runtime-Routing-Control)
- [Network Endpoint Controls](Network-Endpoint-Controls)
- [Operational Boundaries](Known-Limitations)
- [State, Lifecycle, and Limits](State-Lifecycle-and-Limits)

Important conventional-Linux behavior: the repository-managed `aismixer`
systemd unit uses `RuntimeDirectory=aismixer`, the installer installs
`/usr/local/bin/aismixerctl`, install enables but does not start the `aismixer`
service, update restarts the `aismixer` service, and uninstall preserves
`/etc/aismixer` unless `--purge-config` is used. OpenWrt uses the separate
APK/procd path linked above.
