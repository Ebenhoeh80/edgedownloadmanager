# Edge Download Manager

[![Patrocinar en GitHub](https://img.shields.io/badge/%E2%9D%A4%20Sponsor%20on%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Ebenhoeh80)
[![Donar con PayPal](https://img.shields.io/badge/%E2%9D%A4%20Donate-PayPal-00457C.svg?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/pool/9p84qTHCFr?sr=wccr)
[![Buy Me a Coffee](https://img.shields.io/badge/%E2%98%95%20Buy%20me%20a%20coffee-FFDD00.svg?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/daneben)



[English](README.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · Español · [Changelog](CHANGELOG.md) · [Release Notes](RELEASE_NOTES.md)

Una extensión de Microsoft Edge (Manifest V3) lista para producción que ofrece descargas paralelas en varios flujos con seguimiento de velocidad, pausa/reanudación y una interfaz moderna en modo oscuro.

---

## Aviso de seguridad (v1.9.6)

La clave de firma que antes estaba incluida en este repositorio se considera comprometida. No descargues, instales ni redistribuyas el antiguo `edge-download-manager.crx`. La versión 1.9.6 está firmada con una clave recién generada que se guarda fuera del repositorio. La nueva clave da lugar a un **nuevo ID de extensión**, por lo que una instalación existente no puede actualizarse en su sitio: desinstala la extensión antigua e instala explícitamente el nuevo paquete. La rotación y el almacenamiento de la clave de firma se gestionan fuera del control de versiones; consulta las [Release Notes](RELEASE_NOTES.en.md) y el [Changelog](CHANGELOG.en.md).

---

## Inicio rápido: cargar en Edge

1. **Generar iconos provisionales** (necesario una vez):
   ```
   node generate-icons.js
   ```
   Esto crea `icons/icon16.png`, `icon48.png`, `icon128.png`.  
   Sustitúyelos por PNG reales antes de publicar.

2. **Abre Edge** y ve a `edge://extensions/`

3. Activa el **modo de desarrollador** (interruptor arriba a la derecha)

4. Haz clic en **„Load unpacked“** y selecciona la carpeta `edge-download-manager/`

5. El icono de la extensión aparece en la barra de herramientas; haz clic en él para abrir el popup.

---

## Arquitectura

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

### Flujo de datos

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

### Decisiones de diseño clave

| Decisión | Motivo |
|---|---|
| Envío de estado basado en alarmas | Los service workers pueden suspenderse; las alarmas los reactivan de forma fiable |
| `chrome.downloads.download()` para guardar | No hacen falta trucos con `<a download>`; gestiona archivos grandes de forma segura |
| Ventana deslizante de velocidad de 5 segundos | Evita que los picos de carga distorsionen la velocidad mostrada |
| Metadatos de chunks persistidos, datos no | Los blobs `Uint8Array` son demasiado grandes para `chrome.storage.local`; solo se guarda el progreso |
| `MAX_CONCURRENT_DOWNLOADS = 3` | Evita agotar el pool de conexiones del navegador |

---

## Permisos explicados

| Permiso | Motivo |
|---|---|
| `downloads` | Abre el diálogo nativo de guardado mediante `chrome.downloads.download()` |
| `storage` | Mantiene la lista de descargas entre aperturas del popup y reinicios del SW |
| `alarms` | Envío periódico del estado al popup (alternativa compatible con SW a `setInterval`) |
| Permiso de host `<all_urls>` | Necesario para hacer `fetch()` de URL de archivos arbitrarias desde el contexto del SW |

---

## Limitaciones / trabajo futuro

- **Los datos de los chunks no se persisten**: si el SW se detiene durante una descarga, esta se reinicia desde 0 (no desde el desplazamiento en bytes). Solución: escribir los chunks en `IndexedDB`.
- **Sin soporte de autenticación**: añade cabeceras de solicitud personalizadas en las opciones de `addDownload()`.
- **Los iconos son marcadores SVG**: sustitúyelos por PNG reales para la tienda Edge Add-ons.

---

## ❤️ Apoyar este proyecto

<div align="center">

**Desarrollo y mantengo este proyecto en mi tiempo libre y asumo yo mismo los costes corrientes: mi tiempo, la electricidad, las herramientas y el equipo informático.**

El patrocinio es voluntario y no compra soporte, funciones ni tiempos de respuesta. Cada aportación, por pequeña que sea, ayuda. ¡Gracias! 🙏

<a href="https://github.com/sponsors/Ebenhoeh80">
  <img src="https://img.shields.io/badge/%E2%9D%A4%20Patrocinar%20en%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Patrocinar en GitHub" height="42">
</a>
<a href="https://www.paypal.com/pool/9p84qTHCFr?sr=wccr">
  <img src="https://img.shields.io/badge/%E2%9D%A4%20Donar%20con%20PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="Donar con PayPal" height="42">
</a>
<a href="https://buymeacoffee.com/daneben">
  <img src="https://img.shields.io/badge/%E2%98%95%20Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee" height="42">
</a>

</div>
