# ChefCity

Recetas de todos los días con ingredientes cotidianos. Cada día sugiere un desayuno, un almuerzo, una merienda y una cena, y cada persona arma su propio libro de recetas: puede guardar las recomendadas y agregar las suyas, con foto.

## Qué hay en esta carpeta

| Archivo / carpeta | Para qué sirve |
|---|---|
| `index.html` | La app completa (diseño, recetas y funcionamiento). |
| `logo.png` | Logo que se ve en el encabezado y en la pestaña del navegador. |
| `img/` | Fotos de las 40 recetas (`a1.jpg`, `c3.jpg`, etc.). |
| `img/t/` | Miniaturas cuadradas de esas fotos, para "Mi libro". |
| `icons/` | Íconos para instalar la app en el celular. |
| `manifest.webmanifest` | Nombre, colores e íconos de la app instalada. |

## Cómo publicarla en GitHub Pages

1. En GitHub, creá un repositorio **público** (por ejemplo `chefcity`).
2. Entrá al repositorio, tocá **Add file → Upload files** y arrastrá **todo lo que está dentro de esta carpeta**: los archivos y las carpetas `img` e `icons`. No arrastres la carpeta contenedora, solo su contenido, para que `index.html` quede en la raíz del repositorio.
3. Tocá **Commit changes**.
4. Andá a **Settings → Pages**. En *Build and deployment*, elegí **Source: Deploy from a branch**, rama **main** y carpeta **/ (root)**. Tocá **Save**.
5. En uno o dos minutos la app queda publicada en:
   `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`

## Instalarla en el celular

Abrí la dirección en el celular:

- **Android (Chrome):** menú ⋮ → *Agregar a la pantalla principal* o *Instalar app*.
- **iPhone (Safari):** botón Compartir → *Agregar a pantalla de inicio*.

Se abre a pantalla completa, con el ícono y el nombre de ChefCity.

## Para tener en cuenta

- **El libro de recetas se guarda en cada dispositivo.** Las recetas guardadas y las propias quedan en el navegador de cada persona. No se comparten entre usuarios ni pasan de un dispositivo a otro, y se pierden si se borran los datos del navegador.
- **Las tipografías se cargan de Google Fonts**, así que la primera vez hace falta conexión a internet.
- **Cambiar una foto:** reemplazá el archivo en `img/` (y su miniatura en `img/t/`) con el mismo nombre. Las fotos están en 1100 px de ancho, y las miniaturas en 240 × 240.
