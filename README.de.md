# Edge Download Manager

[![Sponsor auf GitHub](https://img.shields.io/badge/%E2%9D%A4%20Sponsor%20auf%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Ebenhoeh80)
[![Über PayPal spenden](https://img.shields.io/badge/%E2%9D%A4%20Über%20PayPal%20spenden-00457C.svg?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/pool/9p84qTHCFr?sr=wccr)
[![Buy Me a Coffee](https://img.shields.io/badge/%E2%98%95%20Buy%20me%20a%20coffee-FFDD00.svg?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/daneben)



English · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Changelog](CHANGELOG.de.md) · [Release Notes](RELEASE_NOTES.de.md)

Eine produktionsreife Microsoft-Edge-Erweiterung (Manifest V3), die parallele Downloads mit mehreren Streams, Geschwindigkeitsanzeige, Pause/Fortsetzen und einer modernen Dark-Mode-Oberfläche bietet.

---

## Sicherheitshinweis (v1.9.6)

Der bisher in diesem Repository abgelegte Signaturschlüssel gilt als kompromittiert. Bitte laden Sie die alte `edge-download-manager.crx` nicht herunter, installieren Sie sie nicht und geben Sie sie nicht weiter. Version 1.9.6 wird mit einem neu erzeugten Schlüssel signiert, der außerhalb des Repos aufbewahrt wird. Der neue Schlüssel führt zu einer **neuen Extension-ID**; eine bestehende Installation kann daher nicht aktualisiert werden. Deinstallieren Sie die alte Erweiterung und installieren Sie das neue Paket ausdrücklich neu. Rotation und Aufbewahrung des Signaturschlüssels erfolgen außerhalb der Versionsverwaltung; siehe [Release Notes](RELEASE_NOTES.de.md) und [Changelog](CHANGELOG.de.md).

---

## Schnellstart – In Edge laden

1. **Platzhalter-Icons generieren** (einmalig erforderlich):
   ```
   node generate-icons.js
   ```
   Damit werden `icons/icon16.png`, `icon48.png`, `icon128.png` erstellt.  
   Vor der Veröffentlichung durch echte PNGs ersetzen.

2. **Edge öffnen** und zu `edge://extensions/` navigieren

3. **Entwicklermodus** aktivieren (Schalter oben rechts)

4. Auf **„Load unpacked“** klicken und den Ordner `edge-download-manager/` auswählen

5. Das Erweiterungssymbol erscheint in der Symbolleiste – anklicken, um das Popup zu öffnen.

---

## Architektur

```
edge-download-manager/
├── manifest.json              MV3 manifest – permissions, SW entry, popup
├── generate-icons.js          One-time icon generator (Node.js)
├── icons/
│   ├── icon16.png
│   ├── icon48.png
│   └── icon128.png
├── background/
│   ├── service-worker.js      SW entry: message router, alarm-based broadcast
│   ├── downloadManager.js     Core download logic (chunks, streams, speed)
│   └── utils.js               Shared helpers (formatBytes, mergeChunks, …)
└── popup/
    ├── popup.html             Popup shell with <template> for list items
    ├── popup.js               View layer: DOM reconciliation, sends messages to SW
    └── popup.css              Design-token-based CSS, full dark-mode support
```

### Datenfluss

```
User clicks "Download"
        │
        ▼
  popup.js  ──sendMessage──►  service-worker.js
                                     │
                              DownloadManager
                                     │
                          ┌─────────┴──────────┐
                     HEAD request          Chunk workers (N streams)
                     (get size,            fetch byte ranges in parallel
                      range support)       with retry + back-off
                          └─────────┬──────────┘
                                    │ mergeChunks()
                                    ▼
                             chrome.downloads.download()
                             (native save dialog)

  chrome.alarms (every 2s)  ──pushState──►  popup.js (re-renders list)
```

### Wichtige Designentscheidungen

| Entscheidung | Grund |
|---|---|
| Alarm-basierte Statusübertragung | Service Workers können angehalten werden; Alarms wecken sie zuverlässig auf |
| `chrome.downloads.download()` zum Speichern | Keine `<a download>`-Tricks nötig; große Dateien sicher verarbeitet |
| Rollierendes 5-Sekunden-Geschwindigkeitsfenster | Verhindert, dass Lastspitzen die angezeigte Geschwindigkeit verzerren |
| Chunk-Metadaten persistiert, Daten nicht | `Uint8Array`-Blobs sind zu groß für `chrome.storage.local`; gespeichert wird nur der Fortschritt |
| `MAX_CONCURRENT_DOWNLOADS = 3` | Verhindert die Erschöpfung des Browser-Verbindungspools |

---

## Berechtigungen im Detail

| Berechtigung | Warum |
|---|---|
| `downloads` | Löst den nativen Speicherdialog über `chrome.downloads.download()` aus |
| `storage` | Speichert die Downloadliste über Popup-Öffnungen und SW-Neustarts hinweg |
| `alarms` | Periodische Statusübertragung an das Popup (SW-sichere Alternative zu `setInterval`) |
| `<all_urls>` Host-Berechtigung | Notwendig, um aus dem SW-Kontext beliebige Datei-URLs mit `fetch()` abzurufen |

---

## Einschränkungen / Zukünftige Arbeiten

- **Chunk-Daten werden nicht persistiert** – wird der SW während eines Downloads beendet, startet der Download erneut bei 0 (nicht beim Byte-Offset). Lösung: Chunks in `IndexedDB` schreiben.
- **Keine Authentifizierungsunterstützung** – benutzerdefinierte Request-Header in den `addDownload()`-Optionen ergänzen.
- **Icons sind SVG-Platzhalter** – für den Edge-Add-ons-Store durch echte PNGs ersetzen.

---

## ❤️ Dieses Projekt unterstützen

<div align="center">

**Ich entwickle und pflege dieses Projekt in meiner Freizeit und trage die laufenden Kosten selbst – meine Zeit, Strom, Werkzeuge und IT-Ausrüstung.**

Sponsoring ist freiwillig und kauft weder Support, Funktionen noch Reaktionszeiten. Jeder Beitrag, so klein er auch ist, hilft. Vielen Dank! 🙏

<a href="https://github.com/sponsors/Ebenhoeh80">
  <img src="https://img.shields.io/badge/%E2%9D%A4%20Sponsor%20auf%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor auf GitHub" height="42">
</a>
<a href="https://www.paypal.com/pool/9p84qTHCFr?sr=wccr">
  <img src="https://img.shields.io/badge/%E2%9D%A4%20Über%20PayPal%20spenden-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="Über PayPal spenden" height="42">
</a>
<a href="https://buymeacoffee.com/daneben">
  <img src="https://img.shields.io/badge/%E2%98%95%20Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee" height="42">
</a>

</div>
