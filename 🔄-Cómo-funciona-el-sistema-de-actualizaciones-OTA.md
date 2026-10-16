# 🔄 Sistema de Actualizaciones OTA (Over-The-Air)

Panda incluye un sistema de autoinstalación de actualizaciones construido directamente con Node.js, sin necesidad de instaladores complejos.

## Flujo de Actualización

1. **El Comprobador:** Cuando el usuario pulsa "Buscar actualizaciones" en Ajustes, el navegador hace una petición a `https://panda.erikhub.com/update/version.json`.
2. **Comparación:** Si la versión del JSON del servidor es mayor que la variable `PANDA_VERSION` del código local, se activa la actualización.
3. **Descarga y Escritura:** 
   * Se descarga el nuevo código fuente desde `https://panda.erikhub.com/update/index.html`.
   * Utilizando el módulo `fs` (File System) de Node.js, el navegador accede a su propia ruta (`__dirname`) y sobrescribe el archivo `index.html` de tu disco duro con el nuevo código recién descargado.
4. **Reinicio:** Tras 2 segundos, el navegador ejecuta `window.location.reload()`, cargando el nuevo código al instante.

*Nota: Este sistema funciona porque `contextIsolation` está desactivado temporalmente para permitir usar `require('fs')` desde el frontend, permitiendo la actualización en caliente.*