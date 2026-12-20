# nura-web

Sitio estático de Nura: HTML + CSS, sin frameworks, sin JavaScript, sin paso de build.

```
index.html             página principal
privacidad/index.html  aviso de privacidad (BORRADOR, con noindex)
styles.css
favicon.svg
```

## Verlo en tu computadora

Los enlaces usan carpetas (`privacidad/`), así que conviene abrirlo con un servidor local
desde esta carpeta:

```powershell
deno run --allow-net --allow-read jsr:@std/http/file-server --host 127.0.0.1 --port 8000
```

y abrir http://127.0.0.1:8000

## Publicarlo gratis

### Opción A: Cloudflare Pages (recomendada)

Sin git:
1. Crea una cuenta gratis en https://dash.cloudflare.com
2. Workers & Pages → Create → Pages → "Upload assets" (subir archivos).
3. Ponle nombre al proyecto (ej. `nura`) y arrastra esta carpeta completa.
4. Queda en `https://nura.pages.dev` y `https://nura.pages.dev/privacidad/`.
5. Para actualizar: en el proyecto → "Create deployment" y vuelve a subir la carpeta.

Con git (se publica solo en cada push): sube esta carpeta a un repo de GitHub y en
Cloudflare Pages elige "Connect to Git". Build command: vacío. Output directory: `/`.

Dominio propio (opcional): en el proyecto → Custom domains.

### Opción B: GitHub Pages

1. Crea un repositorio público en GitHub (ej. `nura-web`) y sube estos archivos a la rama `main`.
2. Settings → Pages → Source: "Deploy from a branch" → `main` / `(root)` → Save.
3. Queda en `https://<tu-usuario>.github.io/nura-web/` y `.../nura-web/privacidad/`.

En el plan gratis de GitHub Pages el repositorio tiene que ser público.

## Antes de usar el aviso de privacidad

- Es un BORRADOR: debe revisarlo un abogado (la ley mexicana de datos personales cambió en 2025).
- Completar los textos marcados en amarillo.
- Cuando sea definitivo: quitar el letrero de borrador y la línea `<meta name="robots" content="noindex">`.
- Su URL va en `privacy_notice_url` de cada `businesses/<slug>.json` del bot.
