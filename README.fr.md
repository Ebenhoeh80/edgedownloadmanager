# Edge Download Manager

[![Sponsoriser sur GitHub](https://img.shields.io/badge/%E2%9D%A4%20Sponsor%20on%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Ebenhoeh80)
[![Faire un don via PayPal](https://img.shields.io/badge/%E2%9D%A4%20Donate-PayPal-00457C.svg?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/pool/9p84qTHCFr?sr=wccr)
[![Buy Me a Coffee](https://img.shields.io/badge/%E2%98%95%20Buy%20me%20a%20coffee-FFDD00.svg?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/daneben)



[English](README.md) · [Deutsch](README.de.md) · Français · [Español](README.es.md) · [Changelog](CHANGELOG.md) · [Release Notes](RELEASE_NOTES.md)

Une extension Microsoft Edge (Manifest V3) prête pour la production, qui assure des téléchargements parallèles sur plusieurs flux avec suivi de la vitesse, pause/reprise et une interface moderne en mode sombre.

---

## Avis de sécurité (v1.9.6)

La clé de signature précédemment fournie dans ce dépôt est considérée comme compromise. Ne téléchargez pas, n'installez pas et ne redistribuez pas l'ancien `edge-download-manager.crx`. La version 1.9.6 est signée avec une clé nouvellement générée, conservée en dehors du dépôt. La nouvelle clé entraîne un **nouvel ID d'extension** ; une installation existante ne peut donc pas être mise à jour sur place : désinstallez l'ancienne extension et installez explicitement le nouveau paquet. La rotation et le stockage de la clé de signature sont gérés hors du contrôle de version ; voir les [Release Notes](RELEASE_NOTES.en.md) et le [Changelog](CHANGELOG.en.md).

---

## Démarrage rapide – Chargement dans Edge

1. **Générer les icônes provisoires** (requis une seule fois) :
   ```
   node generate-icons.js
   ```
   Cela crée `icons/icon16.png`, `icon48.png`, `icon128.png`.  
   Remplacez-les par de vrais PNG avant toute publication.

2. **Ouvrez Edge** et accédez à `edge://extensions/`

3. Activez le **mode développeur** (bouton en haut à droite)

4. Cliquez sur **„Load unpacked“** et sélectionnez le dossier `edge-download-manager/`

5. L'icône de l'extension apparaît dans la barre d'outils – cliquez dessus pour ouvrir le popup.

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

### Flux de données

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

### Décisions de conception clés

| Décision | Raison |
|---|---|
| Diffusion de l'état par alarmes | Les service workers peuvent être suspendus ; les alarmes les réveillent de façon fiable |
| `chrome.downloads.download()` pour l'enregistrement | Pas besoin d'astuces `<a download>` ; gère sûrement les gros fichiers |
| Fenêtre glissante de vitesse de 5 secondes | Évite que des pics ponctuels faussent la vitesse affichée |
| Métadonnées des chunks persistées, données non | Les blobs `Uint8Array` sont trop volumineux pour `chrome.storage.local` ; seule la progression est sauvegardée |
| `MAX_CONCURRENT_DOWNLOADS = 3` | Évite d'épuiser le pool de connexions du navigateur |

---

## Permissions expliquées

| Permission | Pourquoi |
|---|---|
| `downloads` | Déclenche la boîte de dialogue d'enregistrement native via `chrome.downloads.download()` |
| `storage` | Conserve la liste des téléchargements entre les ouvertures du popup et les redémarrages du SW |
| `alarms` | Diffusion périodique de l'état vers le popup (alternative compatible SW à `setInterval`) |
| Permission d'hôte `<all_urls>` | Nécessaire pour `fetch()` d'URL de fichiers arbitraires depuis le contexte du SW |

---

## Limites / travaux futurs

- **Les données des chunks ne sont pas persistées** – si le SW est arrêté en cours de téléchargement, celui-ci redémarre à 0 (et non au décalage d'octets). Solution : écrire les chunks dans `IndexedDB`.
- **Pas de prise en charge de l'authentification** – ajoutez des en-têtes de requête personnalisés dans les options de `addDownload()`.
- **Les icônes sont des espaces réservés SVG** – remplacez-les par de vrais PNG pour le store Edge Add-ons.

---

## ❤️ Soutenir ce projet

<div align="center">

**Je développe et maintiens ce projet pendant mon temps libre et je couvre moi-même les frais courants – mon temps, l'électricité, les outils et l'équipement informatique.**

Le sponsoring est facultatif et n'achète ni support, ni fonctionnalités, ni délais de réponse. Chaque contribution, même modeste, aide. Merci ! 🙏

<a href="https://github.com/sponsors/Ebenhoeh80">
  <img src="https://img.shields.io/badge/%E2%9D%A4%20Sponsoriser%20sur%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsoriser sur GitHub" height="42">
</a>
<a href="https://www.paypal.com/pool/9p84qTHCFr?sr=wccr">
  <img src="https://img.shields.io/badge/%E2%9D%A4%20Faire%20un%20don%20via%20PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="Faire un don via PayPal" height="42">
</a>
<a href="https://buymeacoffee.com/daneben">
  <img src="https://img.shields.io/badge/%E2%98%95%20Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee" height="42">
</a>

</div>
