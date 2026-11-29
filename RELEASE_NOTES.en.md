# Release Notes – v1.9.6

[Deutsch](RELEASE_NOTES.md) · [Changelog (EN)](CHANGELOG.en.md) · [README (EN)](README.md)

## Security notice

The signing key previously stored in the repository is considered compromised. Removing the files from the current tree does not change the history: the old key must be treated as invalid permanently. The old `edge-download-manager.crx` must no longer be redistributed or installed. A new key and a CRX signed with it were generated outside the repository (path and contents remain unpublished); this results in a new extension ID. **This GitHub release contains source and documentation, no signed CRX** – the distributable package must be provided outside the repository.

## What changed

- `manifest.json` set to version `1.9.6`.
- `edge-download-manager.pem` and `edge-download-manager.crx` removed from the index and working tree.
- `.gitignore` extended with `*.pem` and `*.crx` so signing material cannot be committed again.
- German and English documentation added with reciprocal links.
- No upgrade URL exists in the repository that would need changing; no version indication in the current README is outdated.

## Upgrade instructions for users

1. Uninstall the existing extension installation.
2. Delete the old `edge-download-manager.crx` and do not pass it on.
3. Install the new package signed with the new key. Because the extension ID changed, this is a fresh installation, not an in-place update.
4. Re-check settings and the known download folder if necessary.

## Notes for maintainers

- The new signing key is stored and rotated outside the repository and must never be committed. Signing the CRX is also performed outside version control.
- The compromised old key must also be checked and replaced in store entries, distributors and backups.
- No key values and no CRX contents are published in this repository.

See also the [Changelog](CHANGELOG.en.md) and the [German version](RELEASE_NOTES.md).
