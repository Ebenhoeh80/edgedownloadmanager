# Changelog

[English](CHANGELOG.en.md) · [Release Notes (DE)](RELEASE_NOTES.md) · [README (DE)](README.de.md)

## [1.9.6] – Sicherheits-Release

### Sicherheit

- Der zuvor im Repository abgelegte Signaturschlüssel gilt als **kompromittiert** und wird nicht mehr verwendet.
- Die alte `edge-download-manager.crx` darf nicht mehr installiert, heruntergeladen oder weiterverteilt werden.
- Ein neuer Signaturschlüssel wurde außerhalb des Repos erzeugt. Dadurch ergibt sich eine **neue Extension-ID**; bestehende Installationen müssen deinstalliert und neu installiert werden.
- `edge-download-manager.pem` und `edge-download-manager.crx` wurden aus dem Baum entfernt; `.gitignore` blockt `*.pem` und `*.crx`.
- Rotation, Aufbewahrung und Signieren erfolgen außerhalb der Versionsverwaltung. Es werden keine Schlüsselwerte oder Paket-Inhalte in diesem Repository gespeichert.
- Das Entfernen aus dem aktuellen Baum bereinigt **nicht** die Historie: Der alte Schlüssel bleibt dauerhaft kompromittiert und muss auch außerhalb des Repos (Store, Verteiler, Backups) als ungültig behandelt werden.

### Technisch

- `manifest.json`: Version auf `1.9.6` gesetzt.
- Keine Änderung an `update_url`: Im Repository ist keine Upgrade-URL definiert, die auf die alte CRX verweist.

Für die Upgrade-Anleitung siehe die [Release Notes](RELEASE_NOTES.md). Die englische Fassung steht unter [CHANGELOG.en.md](CHANGELOG.en.md).
