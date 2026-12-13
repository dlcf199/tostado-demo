# Tostado — landing de ejemplo

Sitio de una sola página para un café de especialidad ficticio en Güemes, Córdoba.
Es la muestra que se le pasa a un negocio chico para que vea cómo quedaría la suya.

## Archivos
- `index.html` — todo el sitio (HTML + CSS + 20 líneas de JS). Sin framework, sin build.
- `hero.jpg` / `hero-m.jpg` — hero desktop (1400x860) y mobile (1000x1400, entra por `<picture>`).
- `about.jpg`, `g1..g4.jpg` — fotos de sección y galería.
- `fonts/` — Fraunces (display) e Inter (texto), woff2 subset latin, servidos locales.

## Deploy
Arrastrar la carpeta a Cloudflare Pages (o cualquier estático). No necesita servidor ni variables.
Costo: 0. Dominio: el que ya tenga el cliente, o uno nuevo.

## Qué cambiar por cliente
1. Nombre y logo del header/footer.
2. `hero.jpg` y `hero-m.jpg` (fotos del local; el resto de la galería).
3. Menú/servicios y precios.
4. Dirección, horarios y el número de WhatsApp: hoy es un placeholder (`5493515550000`) en 4 links `wa.me` y en el `tel:`.
5. Instagram, mapa (`maps.google.com/?q=...`) y el JSON-LD del final (nombre, dirección, horarios).
6. El pie: "Sitio de ejemplo · diseño y desarrollo heladeradragon.com.ar" se saca cuando es un cliente real.

## Notas
- Respeta la grilla de 8 px, escala 12/14/16/20 + display, y tiene modo claro/oscuro por tokens.
- Fotos: Unsplash (licencia libre para uso comercial). Para un cliente real van las fotos del local.
- Mobile primero: barra fija de WhatsApp que aparece al salir del hero.
