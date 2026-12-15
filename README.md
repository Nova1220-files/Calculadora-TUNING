# Calculadora de T.U.N.I.N.G. · Ultra Rumble — publicación en hosting propio

Paquete completo de la calculadora **v96**, listo para publicar gratis en
**GitHub + Cloudflare Pages**, a tu nombre. No necesitas saber programar:
es crear dos cuentas, subir estos archivos y conectarlas. Toma unos
15–30 minutos la primera vez, casi todo esperando que suban las imágenes.

## Qué trae este paquete

| Archivo / carpeta | Qué es |
|---|---|
| `index.html` | La calculadora completa: previa separada al abrir, catálogo, filtros, cálculos, «Más efectos», compartir y reportes |
| `assets/atlas/` | 352 hojas de imágenes WebP (caritas, retratos, iconos y las vistas de skins) |
| `assets/icono-comunidad.jpg` | Icono provisional de la página (logo de la comunidad de Discord: huellas blancas sobre fondo negro) |
| `README.md` | Esta guía |

Datos verificados de esta versión: **42 personajes agrupados · 68 sets ·
1,790 trajes · 5,370 vistas de skin** (5,552 imágenes en total dentro de
las 352 hojas atlas). El paquete pesa unos **264 MB** por las imágenes;
cada archivo por separado pesa menos de 1 MB, así que cabe sin problema
en los planes gratuitos de GitHub y Cloudflare Pages.

Reglas de oro:

- **No renombres** `index.html` ni la carpeta `assets/atlas`, y no muevas
  los archivos de lugar. La página busca las imágenes con rutas relativas
  (`assets/atlas/...`), por eso funciona igual en Cloudflare Pages y en
  GitHub Pages.
- **No hay claves ni secretos en este paquete.** El webhook de Discord
  vive solo como secreto en tu Supabase (`DISCORD_REPORT_WEBHOOK`); nunca
  lo pegues en el repositorio ni en ningún archivo. La dirección de la
  función de reportes que va dentro de `index.html`
  (`https://qjjvobsxesbiipmmosay.supabase.co/functions/v1/reporte-de-error`)
  es pública por diseño, no es una clave.
- El botón de comunidad apunta a `https://discord.gg/6H2dkqFhjx`.

## Paso 1 · Crear tu cuenta y repositorio en GitHub

GitHub es donde vivirá el código y tus respaldos.

1. Entra a <https://github.com> y crea tu cuenta gratuita (o inicia sesión
   si ya la creaste).
2. Arriba a la derecha toca el **+** → **New repository**.
3. **Repository name:** `calculadora-tuning`
4. Déjalo en **Public** (o **Private** si prefieres; Cloudflare puede
   publicar desde un repo privado igual, solo te pedirá autorizar el
   acceso. Como no hay secretos en los archivos, público no expone nada).
5. **No** marques «Add a README file» ni agregues `.gitignore` ni licencia:
   el repositorio debe nacer vacío, porque este paquete ya trae su README.
6. Toca **Create repository**.

## Paso 2 · Subir los archivos al repositorio

Son 354 archivos (casi todos imágenes), así que la forma cómoda es con
**GitHub Desktop**, el programa gratuito de GitHub. La alternativa por la
web funciona, pero tendrías que subir las imágenes en varios lotes.

### Opción A (recomendada): GitHub Desktop

1. Descarga e instala **GitHub Desktop** desde <https://desktop.github.com>
   e inicia sesión con tu cuenta de GitHub.
2. **File → Clone repository** → elige `calculadora-tuning` → **Clone**.
   Esto crea una carpeta `calculadora-tuning` en tu computadora.
3. Descomprime el ZIP del paquete y copia **el contenido** de la carpeta
   `calculadora-tuning-hosting` dentro de la carpeta del repositorio:
   deben quedar `index.html`, `README.md` y la carpeta `assets` en la
   raíz del repo. Ojo: copia el contenido, **no** la carpeta contenedora;
   si queda `calculadora-tuning/calculadora-tuning-hosting/index.html`,
   la página no se encontrará.
4. Vuelve a GitHub Desktop: verás la lista de archivos nuevos. Abajo a la
   izquierda escribe un resumen, por ejemplo `Publicar calculadora v96`,
   y toca **Commit to main**.
5. Toca **Push origin** (arriba). Espera a que termine de subir
   (son ~264 MB; con wifi tranquilo).
6. En github.com, abre tu repositorio y confirma que se ven `index.html`,
   `README.md` y la carpeta `assets` con `atlas` adentro.

### Opción B: subir por la web de GitHub

1. En tu repositorio vacío toca **uploading an existing file** (o
   **Add file → Upload files**).
2. Arrastra primero `index.html` y `README.md`, y toca **Commit changes**.
3. Luego **Add file → Upload files** otra vez y arrastra la carpeta
   `assets` completa. Si GitHub no acepta todos los archivos de una vez,
   sube las imágenes de `assets/atlas` en lotes (por ejemplo de 50 en 50),
   cuidando que queden dentro de `assets/atlas/`, y haz commit en cada lote.
4. **No subas el ZIP** al repositorio: GitHub y Cloudflare necesitan los
   archivos sueltos, no el comprimido.

## Paso 3 · Publicar con Cloudflare Pages

Cloudflare es quien sirve la página al público, gratis, y se actualiza
solo cada vez que subas cambios a GitHub.

1. Crea tu cuenta gratuita en <https://www.cloudflare.com> (o inicia sesión).
2. En el menú de la izquierda entra a **Workers & Pages**.
3. Toca **Create** (o **Create application**) y elige la pestaña **Pages**.
4. Elige **Import an existing Git repository** / **Connect to Git**.
5. Conecta tu cuenta de **GitHub**, autoriza el acceso y selecciona el
   repositorio `calculadora-tuning`. Toca **Begin setup**.
6. Configura el despliegue así, tal cual:
   - **Project name:** `calculadora-tuning`
   - **Production branch:** `main`
   - **Framework preset:** `None`
   - **Build command:** déjalo **vacío** (borra lo que traiga; no hay nada
     que compilar, la página ya está lista)
   - **Build output directory:** la raíz, es decir `/` (si el campo no
     acepta `/`, déjalo vacío o escribe `.`)
7. Toca **Save and Deploy** y espera. La primera vez tarda unos minutos
   porque copia las 352 hojas de imágenes.
8. Al terminar, Cloudflare te da tu dirección pública, algo como
   `https://calculadora-tuning.pages.dev`. Esa es la que compartes con
   tus amigos.

> Alternativa sin Cloudflare: las rutas son relativas, así que el mismo
> repositorio también funciona en GitHub Pages
> (**Settings → Pages → Deploy from a branch → `main` / `(root)`**).
> La ruta principal recomendada es Cloudflare Pages.

## Paso 4 · Verificar que todo funciona

Abre tu dirección `*.pages.dev` en el celular y en la computadora y revisa:

- [ ] Al abrir aparece primero la **pantalla previa** separada, y de ahí
      entras a la calculadora.
- [ ] Como invitado, arriba solo se ven **«Ver Tunings publicados»** y
      **«Vincular Discord»**, y la principal empieza limpia.
- [ ] **Elegir personaje** muestra los personajes con su carita y roles,
      y las imágenes cargan (sin cuadros rotos).
- [ ] El **catálogo global** dice **1,790** trajes; los filtros del
      catálogo y de skins responden, y cada traje muestra sus vistas.
- [ ] Al armar un Tuning, los **cálculos** se mueven y aparece
      **«Más efectos»** con aliados, cartas y Plus Ultra/Caos.
- [ ] Las **tres opciones de compartir** generan su imagen/enlace.
- [ ] **«Unirse a la comunidad de Discord»** abre
      `https://discord.gg/6H2dkqFhjx`.
- [ ] **«Reportar error»**: manda un reporte de prueba (escribe que es
      prueba) y confirma que llega a tu canal privado de Discord. Ese
      envío va de la página a tu función de Supabase
      (`reporte-de-error`) y de ahí, con el webhook guardado como secreto
      en Supabase, a Discord. En el hosting propio ya no hay bloqueo.
- [ ] Recarga la página: la previa vuelve a salir y todo sigue en su lugar.

## Cómo actualizar después

Cada cambio futuro sigue el mismo camino: **editar → subir a GitHub →
Cloudflare publica solo**.

1. Reemplaza en la carpeta del repositorio los archivos nuevos que te
   entreguen (normalmente solo `index.html`; si cambian imágenes, también
   las hojas de `assets/atlas` que se indiquen). Copia encima de los
   anteriores, sin renombrar nada.
2. En GitHub Desktop: escribe un resumen (ej. `Actualizar calculadora`),
   **Commit to main** y **Push origin**. (Por la web: **Add file → Upload
   files**, arrastra los archivos nuevos y confirma; GitHub reemplaza los
   que tengan el mismo nombre.)
3. Cloudflare detecta el cambio y despliega en unos minutos. Puedes ver
   el avance en **Workers & Pages → calculadora-tuning → Deployments**.
4. Abre tu página y verifica. Si ves la versión anterior, casi seguro es
   caché del celular: espera a que el despliegue diga «Success», cierra y
   reabre la pestaña, o prueba en ventana de incógnito.
5. Si una actualización sale mal, en Cloudflare ve a **Deployments**,
   abre el menú **···** del despliegue anterior bueno y elige
   **Rollback** para volver a él mientras se corrige.

No borres la carpeta `assets` al actualizar solo el `index.html`: sin las
hojas atlas la calculadora se queda sin imágenes.

## Si algo falla

- **Error 404 o página en blanco:** `index.html` no quedó en la raíz del
  repositorio (quedó dentro de otra carpeta). Debe verse al abrir el repo
  en github.com, junto a `README.md` y `assets`.
- **La página abre pero sin imágenes:** falta parte de `assets/atlas` o se
  renombró la carpeta. Deben ser **352 archivos** `.webp` dentro de
  `assets/atlas/`.
- **El despliegue de Cloudflare falla:** revisa que **Build command** esté
  vacío, **Framework preset** en `None` y **Build output directory** en la
  raíz (`/`). No hay paso de compilación.
- **Se ve la versión vieja:** el despliegue aún no termina o es caché.
  Revisa **Deployments** en Cloudflare y prueba en incógnito.
- **El reporte no llega a Discord:** entra a tu proyecto de Supabase →
  **Edge Functions → reporte-de-error** y confirma que **Verify JWT**
  sigue apagado y que el secreto `DISCORD_REPORT_WEBHOOK` existe en
  **Edge Functions → Secrets**. Si cambiaste el secreto, vuelve a
  desplegar la función una vez.
- **GitHub no deja subir todo de una vez por la web:** usa GitHub Desktop
  (opción A) o sube las imágenes en lotes más chicos.

## Seguridad, en corto

- Nunca pegues en el repositorio, en archivos ni en chats: el webhook de
  Discord, contraseñas de Supabase/GitHub/Cloudflare, ni claves privadas.
- Lo único «de conexión» que lleva la página es la dirección pública de
  tu función de reportes y la invitación de Discord; ambas son públicas
  por diseño.
- Tus cuentas (GitHub, Cloudflare, Supabase, Discord) quedan a tu nombre:
  la calculadora ya no depende de ningún enlace prestado.
