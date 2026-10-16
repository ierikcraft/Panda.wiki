# 🛠️ Arquitectura y Código Fuente

Panda está construido utilizando **Electron**, lo que permite usar tecnologías web para crear una aplicación de escritorio nativa.

## Archivos Principales

* **`package.json`**: Gestiona las dependencias y scripts de arranque.
* **`main.js`**: Es el proceso principal (Backend / Node.js). Se encarga de:
  * Crear la ventana (`BrowserWindow`).
  * Ocultar los marcos por defecto del sistema (`titleBarStyle: 'hiddenInset'`).
  * Habilitar la etiqueta `<webview>` (crucial para cargar webs externas de forma segura).
* **`index.html`**: Es el proceso de renderizado (Frontend). Contiene toda la lógica visual, animaciones CSS, interacción del DOM y almacenamiento local (`localStorage`).

## ¿Por qué `<webview>` y no `<iframe>`?
Los navegadores estándar bloquean la carga de sitios web importantes (como Google) dentro de un `iframe` por motivos de seguridad (XSS y Clickjacking). Electron nos permite usar la etiqueta especial `<webview>`, que actúa como una pestaña real de Chromium aislada, garantizando compatibilidad total con todas las páginas de internet.