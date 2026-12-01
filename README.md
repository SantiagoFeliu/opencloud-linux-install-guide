# OpenCloud Desktop on Linux

[![Tests](https://github.com/SantiagoFeliu/opencloud-linux-install-guide/actions/workflows/tests.yml/badge.svg)](https://github.com/SantiagoFeliu/opencloud-linux-install-guide/actions/workflows/tests.yml)

A Linux desktop-client installation and lifecycle guide for OpenCloud. Includes scripts for installation, startup, shutdown, status checks and removal. It does not install an OpenCloud server.

## Quick start

Verify the download URL against the official OpenCloud distribution before running:

```bash
curl -fL https://releases.opencloud.io/OpenCloud-latest.AppImage -o OpenCloud.AppImage
chmod +x OpenCloud.AppImage
chmod +x install.sh start.sh stop.sh check.sh uninstall.sh
./install.sh
./start.sh
./check.sh
```

## Verification and safety

- Check system architecture with `uname -m` and the downloaded file with `file OpenCloud.AppImage`.
- Verify the publisher's signature or checksum when available.
- Inspect each script before execution, especially installation and removal paths.
- Confirm the desktop application launches; a successful script exit alone is not proof of functionality.
- Stop the app with `./stop.sh`. Back up configuration before removal.

## Troubleshooting

Execution permissions, architecture compatibility, missing libraries and FUSE support can affect AppImage startup. Check the terminal output and official distribution documentation. Compatibility across every Linux distribution has not been established.

## Contributing

Reproducible installation reports, distribution-specific fixes and documentation improvements are welcome. Include the distribution, architecture and application version, but omit credentials and personal paths. If this guide helps, consider starring the repository.
