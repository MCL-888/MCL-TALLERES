MCL TALLERES - VERSION 1.0 (BASE OPTIMIZADA ANDROID + IDENTIDAD VISUAL)

ARCHIVOS INCLUIDOS PARA SUBIR A GITHUB:
1. index.html      -> Aplicacion principal (PWA, IndexedDB, Identidad visual, Clientes, SKUs extendidos)
2. manifest.json   -> Configuracion de instalacion PWA en Android / Chrome
3. sw.js           -> Service Worker con cache versionada y limpieza automatica de versiones previas
4. icon-192.png    -> Icono de aplicacion 192x192 px
5. icon-512.png    -> Icono de aplicacion 512x512 px (maskable)
6. README.md       -> Guia rapida de publicacion en GitHub Pages

COMO PUBLICAR EN GITHUB PAGES E INSTALAR EN ANDROID:
1. Crea un repositorio PUBLICO en GitHub (por ejemplo: mcl-talleres).
2. Sube los 5 archivos principales (index.html, manifest.json, sw.js, icon-192.png, icon-512.png) a la raiz del repositorio.
3. Ve a Settings > Pages, selecciona Branch: main y carpeta /(root), y guarda.
4. Espera 1-2 minutos a que GitHub genere tu enlace HTTPS.
5. Abre ese enlace desde Chrome en Android, toca el menu (tres puntos) > "Instalar aplicacion".

COMO ACTUALIZAR EN EL FUTURO:
Cada vez que modifiques index.html y lo subas a GitHub, cambia la linea const CACHE_NAME = 'mcl-talleres-v1.0.0'; en sw.js (por ejemplo a v1.0.1) para que los celulares descarguen la nueva version automaticamente.
