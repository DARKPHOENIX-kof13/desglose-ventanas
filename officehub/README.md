# OfficeHub (app instalable)

Suite de oficina en el navegador: documentos, hojas de cálculo, presentaciones, editor de PDF y convertidor de archivos. Todo se procesa en el dispositivo de cada persona; no se sube nada a ningún servidor.

## Archivos
- `index.html`: la app completa.
- `manifest.webmanifest` e `icon-*.png`: hacen que se pueda instalar.
- `sw.js`: la guarda en el dispositivo para abrirla sin internet. Las librerías de conversión se guardan la primera vez que se usan con conexión.

## Publicar en GitHub Pages
1. Crea un repositorio en github.com (por ejemplo `officehub`).
2. Sube todos estos archivos a la raíz (botón **Add file > Upload files**).
3. **Settings > Pages**: *Deploy from a branch*, rama `main`, carpeta `/ (root)`, y guarda.
4. En uno o dos minutos la app queda en `https://TU-USUARIO.github.io/officehub/`.

## Instalar la app
En la app hay un botón **Descargar app** (barra superior, y también en Ajustes) que muestra los pasos según tu dispositivo y permite instalar con un clic cuando el navegador lo permite. También ofrece una copia .html para usar sin internet en computadora.

- **Android (Chrome):** abrir el enlace y pulsar **Instalar app**, o menú ⋮ > Instalar aplicación.
- **iPhone (Safari):** Compartir > Añadir a pantalla de inicio.
- **Computadora (Chrome o Edge):** ícono de instalar en la barra de direcciones.

## Actualizar
1. Reemplaza los archivos cambiados en el repositorio.
2. Sube el número de versión en `sw.js` (`officehub-v1` pasa a `officehub-v2`, y así).
3. En uno o dos minutos GitHub lo publica y las personas lo reciben al abrir la app con internet. No hay que reinstalar.

## APK para Android (opcional)
1. Entra en pwabuilder.com y pega el enlace de la app.
2. Genera el paquete de Android y descárgalo.
3. En el repositorio: Releases > Draft a new release > sube el `.apk` > Publish release.

## Privacidad
GitHub Pages publica la página para cualquiera que tenga el enlace. Si necesitas limitarla a personas concretas, usa Cloudflare Access, Netlify con contraseña o GitHub Enterprise Cloud con Pages privado.

## Seguridad del token (si usas uno para subir cambios)
- Crea un token fine-grained solo para este repositorio, con permiso *Contents: Read and write* y caducidad corta (7 días).
- No lo compartas y bórralo al terminar cada sesión de cambios.

## Administrar desde Claude
`index.html` es un único archivo que sirve igual en el artefacto de Claude y en GitHub Pages: dentro de Claude usa las descargas del artefacto y fuera usa la descarga normal del navegador.

Flujo de trabajo:
1. Pides el cambio en la conversación con Claude.
2. Claude lo aplica y lo publica en el artefacto para que lo pruebes al instante.
3. Cuando lo apruebas, Claude lo sube a este repositorio (necesita un token fine-grained de 7 días, que se vuelve a dar en cada conversación nueva) y sube la versión de `sw.js`.
4. GitHub Pages lo publica en uno o dos minutos y la gente lo recibe al abrir la app con internet.
