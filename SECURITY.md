# Security Policy

[English](SECURITY.md) · [Deutsch](SECURITY.de.md)

## Supported versions

Only the latest `1.9.x` release of Edge Download Manager receives security fixes.

| Version | Supported |
| ------- | --------- |
| 1.9.x   | Yes       |
| < 1.9   | No        |

## Reporting a vulnerability

Please **do not** open a public issue for security problems.

Use GitHub's private vulnerability reporting:

<https://github.com/Ebenhoeh80/edgedownloadmanager/security/advisories/new>

Include as much of the following as possible:

- a short description of the issue and its impact,
- the affected file or feature (for example `background/downloadManager.js`, the offscreen document, the permission model),
- step-by-step reproduction instructions,
- the browser and extension version,
- any proof-of-concept code or screenshots.

Never paste real download URLs, credentials, signing keys or personal data into an
issue, a pull request or a public advisory draft.

## What to expect

- Acknowledgement of the report within 7 days.
- An assessment and, where confirmed, a fix in a patch release.
- Credit in the advisory and changelog if you want to be named.

## Scope

In scope:

- the extension source in this repository (`background/`, `offscreen/`, `popup/`),
- the permission model in `manifest.json`,
- data handling and the local storage used by the extension,
- the release and signing process as documented in the repository.

Out of scope:

- vulnerabilities in Microsoft Edge itself,
- websites you download from,
- findings that require an already compromised browser profile or local administrator access.

## Signing key

The old signing key that was previously committed to this repository is compromised and
must be treated as invalid. It is not used for any current release. See
[CHANGELOG.md](CHANGELOG.md) for details.
