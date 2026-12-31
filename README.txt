MI CAPITAL — instalación y actualización

Contenido:
- index.html: aplicación
- manifest.json: nombre e instalación PWA
- sw.js: caché de la aplicación
- icon.svg, icon-192.png, icon-512.png: iconos de tarjeta bancaria negro y dorado

IMPORTANTE SOBRE LOS DATOS
Los datos se guardan en el almacenamiento local del navegador/dispositivo con la clave micapital22. Esta versión conserva esa clave para intentar mantener los datos existentes. Al abrir por primera vez sin movimientos, crea una sola vez el punto de partida conocido: $800 en Banco del Bienestar, $3,000 en custodia (Papá) y $0 en efectivo. Si ya hay movimientos, no inserta esos saldos automáticamente.

Para actualizar GitHub Pages:
1. Abre el repositorio Mi-Capital en GitHub.
2. Sustituye index.html, manifest.json, sw.js e icon.svg por estos archivos.
3. Confirma los cambios en la rama main.
4. Espera a que GitHub Pages termine de publicar.
5. En el Moto G34 abre la app MI CAPITAL con internet. Si sigue apareciendo la versión anterior, cierra la app completamente y vuelve a abrirla; si es necesario, abre la web en Chrome y recarga.

No borres los datos del sitio ni uses “Borrar almacenamiento”. Antes de cualquier cambio, exporta un respaldo JSON desde Ajustes si tienes movimientos que quieras conservar. El JSON contiene información financiera personal: no lo subas al repositorio público.
