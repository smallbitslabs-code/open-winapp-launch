# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/). The release workflow publishes the
section whose heading matches the `Cargo.toml` version as the GitHub Release notes.

## [Unreleased]

### Security

- Updated `serde_json` to 1.0.157 (RUSTSEC-2026-0649, RUSTSEC-2026-0650,
  RUSTSEC-2026-0659) and replaced yanked `serde`, `pin-project-lite`, and
  `owned_ttf_parser` versions.
- Added a `cargo-deny` policy (`deny.toml`) for the Windows target and
  documented accepted dependency advisories in SECURITY.md.

## [0.1.1] - 2026-12-20

First public release.

### Added

- System tray launcher with a searchable, paged app grid opened by the
  **Ctrl+Alt+E** global hotkey (configurable).
- YAML configuration in `%APPDATA%\AppLauncher\config.yaml`, using nested
  `groups:` or a flat `apps:` list, with automatic reload when the file changes.
  Invalid changes show an error and keep the last valid configuration.
- Optional per-app arguments, working directory, and icon; Windows shell icons
  are used when no icon is set.
- Optional start at sign-in (`--background` keeps the app in the tray).
- Per-user Inno Setup installer that does not require administrator access,
  plus a portable ZIP.

### Security

- Only fully qualified local `.exe` paths are launched. Bare names, relative
  paths, scripts, UNC/device paths, alternate data streams, and network
  executables or working directories are rejected.
- The app refuses to run elevated.

### Known issues

- Binaries and installer are not code-signed; Windows SmartScreen may show an
  unknown-publisher warning.
- Windows 11 x64 only. ARM64-native and 32-bit Windows are not supported.

[Unreleased]: https://github.com/smallbitslabs-code/open-winapp-launch/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/smallbitslabs-code/open-winapp-launch/releases/tag/v0.1.1
