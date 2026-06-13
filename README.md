# Demos HubSincro

Dos demos interactivos desarrollados por **HubSincro** con su identidad visual. Todos los datos (empresas, contactos, prospectos, teléfonos, correos) son **ficticios**, creados con fines demostrativos. La empresa "TransNorte" que aparece en los demos es inventada.

## Contenido

| Archivo | Descripción |
|---|---|
| `index.html` | Página de inicio que enlaza a los dos demos |
| `cotizador.html` | Cotizador de viajes paso a paso (leads, rutas, vehículos, precio en vivo) |
| `seguimiento.html` | App móvil de seguimiento de clientes / CRM (pipeline, agenda, Google Sheets) |
| `assets/` | Logos de HubSincro (versión light para fondos claros, dark para fondos oscuros) |

## Despliegue

Son **archivos estáticos puros** — HTML, CSS y JavaScript en un solo archivo cada uno, sin build, sin dependencias ni backend.

- Publicar la carpeta completa tal cual (los demos referencian `assets/logo_*.png` con rutas relativas).
- Funciona en GitHub Pages, Netlify, Vercel, o copiando la carpeta a cualquier hosting/subdirectorio de un sitio existente.
- Única dependencia externa: Google Fonts (Inter), cargada por CDN.

Ejemplo: si se copia a `/demos/` del sitio, las URLs quedan:

- `/demos/` → índice
- `/demos/cotizador.html`
- `/demos/seguimiento.html`

## Notas

- El demo de seguimiento guarda datos en `localStorage` (modo demo local) y opcionalmente sincroniza con Google Sheets vía Apps Script.
- Paleta de marca: navy `#0B1F3A`, azul `#2F80ED`, soft blue `#DCEBFF`. Tipografía: Inter.

---

HubSincro · Ricardo López Strozzi · ricardo@aoudadai.com
