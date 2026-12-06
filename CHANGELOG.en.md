# Changelog

[English](CHANGELOG.md) · [Deutsch](CHANGELOG.de.md)

## [Unreleased]

### Changed

- The README is now available in English (primary), German, French and Spanish, with a consistent language switcher. The support badge links now point to the correct targets.

## [1.9.6] – Security release

### Security

- The signing key previously stored in this repository is considered **compromised** and is no longer used.
- The old `edge-download-manager.crx` must no longer be installed, downloaded or redistributed.
- A new signing key was generated outside the repository. This results in a **new extension ID**; existing installations must be uninstalled and installed again.
- `edge-download-manager.pem` and `edge-download-manager.crx` were removed from the tree; `.gitignore` blocks `*.pem` and `*.crx`.
- Rotation, storage and signing happen outside version control. No key values or package contents are stored in this repository.
- Removing the files from the current tree does **not** clean the history: the old key stays compromised permanently and must also be treated as invalid outside the repository (store, distributors, backups).

### Technical

- `manifest.json`: version set to `1.9.6`.
- No `update_url` change: the repository defines no upgrade URL pointing to the old CRX.

For upgrade instructions see the [Release Notes](RELEASE_NOTES.en.md). The German version is available at [CHANGELOG.md](CHANGELOG.md).
