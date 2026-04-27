# LegalTime AI — Release Artifacts

This repository hosts the public release artifacts (DMG, ZIP, NSIS installer, `latest-mac.yml`, `latest.yml`) for the **[LegalTime AI](https://legaltime.ai)** desktop app.

It exists so that the auto-updater bundled into shipped builds can fetch updates **without a credential**. The application source code is private and lives in a separate repository.

## What's here

Each release tag (`vX.Y.Z`) corresponds to a desktop release and contains:

- **macOS:** signed + notarized `.dmg` and `.zip`, plus `latest-mac.yml` (the [electron-updater](https://www.electron.build/auto-update) feed manifest)
- **Windows:** signed `.exe` (NSIS installer) plus `latest.yml`

## How updates work

The desktop app (built on Electron + electron-updater) polls this repo every 30 minutes. When a newer tag is published, the app downloads the artifact in the background and restarts onto the new version automatically.

## Releasing

Releases are pushed by CI in the private source repo when a `vX.Y.Z` tag is created there. Do not push manually here.

## Reporting issues

Please report bugs and feature requests via the LegalTime AI in-app feedback channel. This repo only hosts binary artifacts; it does not accept issues or pull requests.
