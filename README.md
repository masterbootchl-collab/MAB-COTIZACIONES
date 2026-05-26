# MAB Automatización SPA · Despliegue Cloudflare Pages

Esta carpeta contiene la app lista para publicar en **Cloudflare Pages**.

## Estructura

```
cloudflare-deploy/
├── index.html              # Entrada principal
├── app.css                 # Estilos globales
├── manifest.webmanifest    # PWA manifest
├── sw.js                   # Service Worker (offline-first)
├── _headers                # Reglas de cache y MIME para Cloudflare
├── _redirects              # Fallback SPA
├── assets/
│   ├── logo-mab.png
│   └── mab-logo.png
└── src/
    ├── seed.jsx
    ├── store.jsx
    ├── auth.jsx
    ├── ui.jsx
    ├── views-materials.jsx
    ├── views-hh.jsx
    ├── views-quote.jsx
    ├── views-print.jsx
    ├── views-backup.jsx
    ├── views-accounting.jsx
    ├── tweaks.jsx
    └── app.jsx
```

## Cómo desplegar

### Opción A — Direct Upload (la más rápida)

1. Comprime esta carpeta en un `.zip` (o súbela como carpeta).
2. Entra a **Cloudflare Dashboard → Workers & Pages → Create → Pages → Upload assets**.
3. Nombra el proyecto, por ejemplo: `mab-automatizacion`.
4. Arrastra el contenido de `cloudflare-deploy/` (no la carpeta misma, sino su interior).
5. Click **Deploy site**.

> ⚠️ Importante: sube el **contenido** de `cloudflare-deploy/`, no la carpeta envolvente. El `index.html` debe quedar en la raíz del sitio.

### Opción B — Wrangler CLI

```bash
npm install -g wrangler
wrangler login
wrangler pages deploy cloudflare-deploy --project-name=mab-automatizacion
```

### Opción C — Git (despliegue continuo)

1. Sube esta carpeta a un repositorio en GitHub/GitLab.
2. En Cloudflare Pages → **Connect to Git**.
3. Build settings:
   - **Build command:** *(vacío — no se requiere build)*
   - **Output directory:** `/` (o `cloudflare-deploy` si la carpeta está dentro del repo)

## Notas

- **No requiere build step.** El proyecto usa Babel Standalone para compilar JSX en el navegador.
- **PWA / Offline:** el Service Worker (`sw.js`) cachea los recursos en el primer ingreso.
- **Tweaks panel:** los valores por defecto están en `index.html` dentro del bloque `EDITMODE`.
- **Dominio personalizado:** una vez desplegado, en Cloudflare Pages → **Custom domains** podés conectar tu dominio.

## Verificación post-deploy

Una vez publicado, abre la URL `*.pages.dev` y verifica:

- ✅ Carga el logo MAB
- ✅ Aparece la pantalla de login
- ✅ La consola (F12) no muestra errores 404 ni de MIME
- ✅ DevTools → Application → Service Workers muestra `sw.js` activo
- ✅ DevTools → Application → Manifest muestra la PWA correctamente
