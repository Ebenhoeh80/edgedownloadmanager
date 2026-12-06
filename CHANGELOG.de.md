# Changelog

[English](CHANGELOG.md) · [Deutsch](CHANGELOG.de.md)

## [Unreleased]

### Changed

- Die README ist jetzt auf Englisch (Hauptfassung), Deutsch, Französisch und Spanisch verfügbar, mit einheitlicher Sprachleiste. Die Links der Support-Badges zeigen jetzt auf die richtigen Ziele.

## [1.9.7] – 05.12.2026

### Behoben

- `offscreen/offscreen.js` enthielt nach dem Message-Listener einen verwaisten Block (`}`, einen Kommentar, `return false;`, `});`). Dadurch ließ sich das gesamte Skript nicht parsen (`SyntaxError: Unexpected token '}'`), und das Offscreen-Dokument hat seinen Listener nie registriert. Jede `CREATE_OBJECT_URL`-Anfrage schlug fehl, sodass **kein Download gespeichert werden konnte**. Die defekte Datei war bereits in `v1.9.6` enthalten. Der verwaiste Block wurde entfernt; `node --check` läuft jetzt für jedes Skript fehlerfrei.
- `manifest.json`: Version auf `1.9.7` gesetzt.

### Hinzugefügt

- GitHub-Actions-CI (`.github/workflows/ci.yml`) führt bei jedem Push und Pull Request `node --check` für alle JavaScript-Dateien aus und prüft, ob `manifest.json` gültiges JSON ist.
- `SECURITY.md` mit dem Ablauf für vertrauliche Sicherheitsmeldungen, dazu die deutsche Fassung `SECURITY.de.md`.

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
