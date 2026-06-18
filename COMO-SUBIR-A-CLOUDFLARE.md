# Cómo subir GeoAxis a Cloudflare Pages

Este sitio ya viene listo para Cloudflare Pages. Las funciones de servidor
(noticias y precios) están en la carpeta `functions/api/` y Cloudflare las
detecta automáticamente. No hay que configurar nada de compilación: es un
sitio estático con funciones.

> El sitio también sigue funcionando en Netlify (las funciones de Netlify
> quedaron en `netlify/functions/`). El mismo código sirve para los dos.

## Opción A — Subida directa (la más simple)

1. Crea una cuenta gratuita en https://dash.cloudflare.com
2. En el panel, ve a **Workers & Pages** → **Create** → pestaña **Pages**.
3. Elige **Upload assets** (subida directa).
4. Ponle un nombre al proyecto (por ejemplo `geoaxis`).
5. Arrastra **todo el contenido de esta carpeta** (incluida la carpeta
   `functions/` y `assets/`). Importante: que `index.html` y la carpeta
   `functions/` queden en la raíz de lo que subes.
6. Presiona **Deploy**.
7. Tu sitio quedará en una dirección tipo `https://geoaxis.pages.dev`.

## Opción B — Conectado a GitHub (se actualiza solo al hacer cambios)

1. Sube esta carpeta a un repositorio de GitHub.
2. En Cloudflare: **Workers & Pages** → **Create** → **Pages** →
   **Connect to Git** y elige el repositorio.
3. Configuración de compilación:
   - **Build command:** (déjalo vacío)
   - **Build output directory:** `/`
4. **Save and Deploy**.

## Cómo comprobar que las funciones quedaron activas

Abre en el navegador, con tu dirección:

    https://TU-PROYECTO.pages.dev/api/news

- Si muestra texto JSON con noticias e `imageUrl` → todo bien.
- Si da 404 → revisa que la carpeta `functions/` haya quedado en la raíz.

Para los precios: `https://TU-PROYECTO.pages.dev/api/market`

## Nota

Cloudflare Pages tiene ancho de banda ilimitado en el plan gratuito y un
límite de tiempo de cálculo por petición. Por eso las funciones solo analizan
la parte inicial de cada página y procesan unas pocas noticias por vez. Si
alguna vez ves un error en las noticias, suele resolverse al recargar
(la respuesta queda cacheada unos minutos).
