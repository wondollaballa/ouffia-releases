# Ouffia Releases

This repository hosts the built, deliverable artifacts for the **Ouffia** Tauri app — installers, binaries, and update manifests for each release.

## What's in here

- Packaged app installers/binaries produced by the Tauri build pipeline (e.g. `.dmg`, `.msi`, `.AppImage`, `.deb`, etc., depending on platform).
- Release metadata used by Tauri's updater (e.g. `latest.json` / update manifest).
- Release notes and version history via [GitHub Releases](https://github.com/wondollaballa/ouffia-releases/releases).

This repo does **not** contain application source code — it's purely a distribution point so users and the app's auto-updater can fetch the latest builds.

## Downloading a release

Grab the latest build from the [Releases](https://github.com/wondollaballa/ouffia-releases/releases) page and download the installer for your platform.

## Auto-updates

If the Ouffia app is configured with Tauri's built-in updater, it will check this repository for new versions and update manifests automatically — no manual download needed for existing installs.

## Publishing a new release

New releases are published here from the main Ouffia application repo's CI/CD pipeline whenever a new version is tagged and built. Each release includes:

1. Platform-specific installers/binaries.
2. An updated manifest file for the auto-updater.
3. Release notes describing changes since the previous version.

## License

See the main Ouffia application repository for license information.
