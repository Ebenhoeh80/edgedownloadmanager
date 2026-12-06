# Edge Download Manager

[![Sponsor on GitHub](https://img.shields.io/badge/%E2%9D%A4%20Sponsor%20on%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Ebenhoeh80)
[![Donate via PayPal](https://img.shields.io/badge/%E2%9D%A4%20Donate-PayPal-00457C.svg?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/pool/9p84qTHCFr?sr=wccr)
[![Buy Me a Coffee](https://img.shields.io/badge/%E2%98%95%20Buy%20me%20a%20coffee-FFDD00.svg?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/daneben)



English · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Changelog](CHANGELOG.md) · [Release Notes](RELEASE_NOTES.md)

A production-ready Microsoft Edge extension (Manifest V3) that provides multi-stream
parallel downloading with speed tracking, pause/resume, and a modern dark-mode UI.

---

## Security notice (v1.9.6)

The signing key previously shipped in this repository is considered compromised.
Do not download, install or redistribute the old `edge-download-manager.crx`.
Version 1.9.6 is signed with a newly generated key that is kept outside the
repository. The new key results in a **new extension ID**, so an existing
installation cannot be updated in place: uninstall the old extension and install
the new package explicitly. Signing key rotation and storage are handled outside
version control; see the [Release Notes](RELEASE_NOTES.en.md) and the
[Changelog](CHANGELOG.en.md).

---

## Quick Start – Load in Edge

1. **Generate placeholder icons** (required once):
   ```
   node generate-icons.js
   ```
   This creates `icons/icon16.png`, `icon48.png`, `icon128.png`.  
   Replace them with real PNGs before publishing.

2. **Open Edge** and navigate to `edge://extensions/`

3. Enable **Developer mode** (toggle, top-right corner)

4. Click **"Load unpacked"** and select the `edge-download-manager/` folder

5. The extension icon appears in the toolbar – click it to open the popup.

---

## Architecture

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

### Data Flow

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

### Key Design Decisions

| Decision | Reason |
|---|---|
| Alarm-based state push | Service Workers can be suspended; alarms wake them reliably |
| `chrome.downloads.download()` for save | No `<a download>` tricks needed; handles large files safely |
| Rolling 5-second speed window | Avoids burst spikes skewing the displayed speed |
| Chunk metadata persisted, data not | `Uint8Array` blobs are too large for `chrome.storage.local`; only progress is saved |
| `MAX_CONCURRENT_DOWNLOADS = 3` | Avoids exhausting the browser's connection pool |

---

## Permissions Explained

| Permission | Why |
|---|---|
| `downloads` | Triggers the native save dialog via `chrome.downloads.download()` |
| `storage` | Persists download list across popup opens / SW restarts |
| `alarms` | Periodic state broadcast to the popup (SW-safe alternative to `setInterval`) |
| `<all_urls>` host permission | Needed to `fetch()` arbitrary file URLs from the SW context |

---

## Limitations / Future Work

- **Chunk data is not persisted** – if the SW is killed mid-download, the download
  restarts from 0 (not from the byte offset). Fix: write chunks to `IndexedDB`.
- **No authentication support** – add custom request headers in `addDownload()` options.
- **Icons are SVG placeholders** – replace with real PNGs for Edge Add-ons store.

---

## ❤️ Support this project

<div align="center">

**I build and maintain this project in my free time and cover the running costs myself — my time, electricity, tools and IT equipment.**

Sponsoring is voluntary and does not buy support, features or response times. Every contribution, however small, helps. Thank you! 🙏

<a href="https://github.com/sponsors/Ebenhoeh80">
  <img src="https://img.shields.io/badge/%E2%9D%A4%20Sponsor%20on%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="GitHub Sponsors" height="42">
</a>
<a href="https://www.paypal.com/pool/9p84qTHCFr?sr=wccr">
  <img src="https://img.shields.io/badge/%E2%9D%A4%20Donate%20via%20PayPal-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="Donate via PayPal" height="42">
</a>
<a href="https://buymeacoffee.com/daneben">
  <img src="https://img.shields.io/badge/%E2%98%95%20Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee" height="42">
</a>

</div>
