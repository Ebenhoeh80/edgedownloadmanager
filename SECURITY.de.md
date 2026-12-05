# Sicherheitsrichtlinie

[English](SECURITY.md) · [Deutsch](SECURITY.de.md)

## Unterstützte Versionen

Nur das jeweils aktuelle Release `1.9.x` von Edge Download Manager erhält Sicherheitskorrekturen.

| Version | Unterstützt |
| ------- | ----------- |
| 1.9.x   | Ja          |
| < 1.9   | Nein        |

## Sicherheitslücke melden

Bitte **kein** öffentliches Issue für Sicherheitsprobleme anlegen.

Nutze die vertrauliche Meldung über GitHub Security Advisories:

<https://github.com/Ebenhoeh80/edgedownloadmanager/security/advisories/new>

Gib so viel wie möglich an:

- eine kurze Beschreibung des Problems und seiner Auswirkung,
- die betroffene Datei oder Funktion (zum Beispiel `background/downloadManager.js`, das Offscreen-Dokument, das Berechtigungsmodell),
- eine Schritt-für-Schritt-Anleitung zum Nachstellen,
- Browser- und Extension-Version,
- Proof-of-Concept-Code oder Screenshots.

Füge niemals echte Download-URLs, Zugangsdaten, Signaturschlüssel oder personenbezogene
Daten in ein Issue, einen Pull Request oder einen öffentlichen Advisory-Entwurf ein.

## Was du erwarten kannst

- Bestätigung des Eingangs innerhalb von 7 Tagen.
- Eine Bewertung und, falls bestätigt, einen Fix in einem Patch-Release.
- Nennung im Advisory und Changelog, wenn du genannt werden möchtest.

## Geltungsbereich

Im Geltungsbereich:

- der Extension-Quellcode in diesem Repository (`background/`, `offscreen/`, `popup/`),
- das Berechtigungsmodell in `manifest.json`,
- Datenverarbeitung und der lokale Speicher der Extension,
- der Release- und Signaturprozess, wie er im Repository dokumentiert ist.

Nicht im Geltungsbereich:

- Schwachstellen in Microsoft Edge selbst,
- Websites, von denen du herunterlädst,
- Befunde, die bereits ein kompromittiertes Browserprofil oder lokale Administratorrechte voraussetzen.

## Signaturschlüssel

Der früher in diesem Repository abgelegte Signaturschlüssel ist kompromittiert und muss als
ungültig behandelt werden. Er wird für kein aktuelles Release verwendet. Details stehen im
[CHANGELOG.de.md](CHANGELOG.de.md).
