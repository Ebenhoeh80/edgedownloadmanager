# Release Notes – v1.9.6

[English](RELEASE_NOTES.en.md) · [Changelog (DE)](CHANGELOG.md) · [README (DE)](README.de.md)

## Sicherheitshinweis

Der Signaturschlüssel, der zuvor im Repository lag, gilt als kompromittiert. Das Entfernen der Dateien aus dem aktuellen Baum ändert nichts an der Historie: der alte Schlüssel muss dauerhaft als ungültig betrachtet werden. Die alte `edge-download-manager.crx` darf nicht weiterverteilt oder installiert werden. Ein neuer Schlüssel und ein damit signiertes CRX wurden außerhalb des Repos erzeugt (Pfad und Inhalt bleiben unveröffentlicht); daraus ergibt sich eine neue Extension-ID. **Dieses GitHub-Release enthält Quellstand und Dokumentation, kein signiertes CRX** – die verteilbare Datei muss außerhalb des Repos bereitgestellt werden.

## Was sich geändert hat

- `manifest.json` auf Version `1.9.6` gesetzt.
- `edge-download-manager.pem` und `edge-download-manager.crx` aus Index und Working Tree entfernt.
- `.gitignore` um `*.pem` und `*.crx` ergänzt, damit kein Signaturmaterial erneut eingecheckt wird.
- Deutschsprachige und englischsprachige Dokumentation mit Gegenlinks ergänzt.
- Keine Upgrade-URL im Repository vorhanden, die geändert werden müsste; keine Versionsangabe in der aktuellen README ist veraltet.

## Upgrade-Anleitung für Nutzerinnen und Nutzer

1. Bestehende Installation der Erweiterung deinstallieren.
2. Alte `edge-download-manager.crx` löschen und nicht weitergeben.
3. Neues, mit dem neuen Schlüssel signiertes Paket installieren. Wegen der neuen Extension-ID ist dies eine Neuinstallation, kein In-Place-Update.
4. Einstellungen und bekannten Downloadordner bei Bedarf erneut prüfen.

## Hinweise für die Wartung

- Der neue Signaturschlüssel wird außerhalb des Repos aufbewahrt und rotiert; er darf niemals committet werden. Das Signieren des CRX erfolgt ebenfalls außerhalb der Versionsverwaltung.
- Der kompromittierte alte Schlüssel ist auch in Store-Einträgen, Verteilern und Backups zu prüfen und dort zu ersetzen.
- In diesem Repository werden keine Schlüsselwerte und keine CRX-Inhalte veröffentlicht.

Siehe auch den [Changelog](CHANGELOG.md) und die [englische Fassung](RELEASE_NOTES.en.md).
