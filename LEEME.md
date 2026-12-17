# Cazabaches · página web

Es un sitio aparte de la app. Súbelo a Netlify como **otro sitio** (por ejemplo `cazabaches-web`), arrastrando esta carpeta en app.netlify.com/drop.

## Antes de subir, cambia 2 cosas en index.html (arriba de todo en el <script>)
- `APP_URL`: el link de tu app en Netlify.
- `CONTACTO`: tu correo de contacto.

También llena tus datos en `privacidad.html` (lo que está entre corchetes), igual que en la app.

## Para que se vea bonito al compartir en WhatsApp y redes
Cuando ya tengas el link de la página, cambia en index.html la línea
`<meta property="og:image" content="img/compartir.png">`
por el link completo, por ejemplo `https://cazabaches-web.netlify.app/img/compartir.png`.

## La lista de espera
- Se guarda en Supabase, tabla **lista_espera** (Table Editor). Solo tú la ves.
- Para invitar testers a Google Play: filtra `celular = android` y copia los correos.
- La columna `origen` te dice de dónde llegó cada persona. Úsalo en tus campañas:
  - `tusitio.netlify.app/?utm_source=tiktok`
  - `tusitio.netlify.app/?utm_source=instagram`
  - Los que se apuntan desde el botón "Invitar por WhatsApp" llegan como `amigo`.

## Cuando tengas tu dominio (por ejemplo cazabaches.mx)
- `cazabaches.mx` → esta página
- `app.cazabaches.mx` → la app
Se configura en Netlify → Domain management. Si cambias el link de la app, actualízalo también en Supabase → Authentication → URL Configuration.
