# Press kit MOAV — código actual

Este paquete contiene la versión actual del Space presskit-moav exportada el 26 de diciembre de 2026.

## Estructura
- `index.html`: página completa.
- `assets/`: todas las imágenes usadas por la página, ya separadas del HTML.

## Para Claude Code
Descomprime este ZIP y abre la carpeta `presskit-moav-codigo-actual` como proyecto. El archivo principal es `index.html`; no busques otro. Mantén la carpeta `assets` junto a `index.html` y no cambies las rutas de las imágenes.

Prompt sugerido:

> Este es el código actual y completo de mi press kit. El archivo principal es index.html y las imágenes están en assets. No rehagas la web desde cero ni cambies diseño, textos, foto, logos, sesiones, actuaciones, rider, hospitality, prensa ni contacto sin que te lo pida. Primero comprueba que index.html abre en local con todas las imágenes. Después prepáralo para desplegar en Vercel con subdominio gratuito .vercel.app y dime los pasos exactos. Quiero además una zona privada con login para editar la información y añadir o cambiar sesiones de SoundCloud sin tocar código.

## Para Vercel sin Claude Code
Sube esta carpeta a un repositorio de GitHub, entra en Vercel con GitHub, pulsa Add New > Project, importa el repositorio y pulsa Deploy. Framework Preset: Other. Root Directory: raíz del repositorio. No necesita build command.
