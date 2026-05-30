# Clínica Dental María Luisa Jiménez — Web

Sitio web one-page para una clínica dental en Ciudad Lineal (Madrid):
implantes, Invisalign, carillas y urgencias. Diseño minimalista editorial,
orientado a conversión (captación de citas) y mobile-first.

🔗 **Web en vivo:** _(se completará al activar GitHub Pages)_

## Características

- Diseño responsive completo (móvil, tablet, escritorio).
- Formularios de cita conectados a **Web3Forms** (recepción por email, sin backend).
- Banner de cookies conforme al **RGPD**: Google Analytics solo se carga tras el consentimiento.
- Páginas legales: Aviso Legal, Privacidad y Cookies (LSSI-CE / RGPD).
- Asistente virtual con respuestas automáticas (FAQ).
- SEO técnico: metadatos, Open Graph y datos estructurados Schema.org `Dentist`.

## Stack

HTML, CSS y JavaScript puro — sin dependencias ni proceso de build.
Se sirve como sitio estático (apto para GitHub Pages, Netlify, Vercel, etc.).

## Estructura

| Archivo | Contenido |
|---|---|
| `index.html` | Web principal (diseño y lógica) |
| `aviso-legal.html` | Aviso legal (LSSI-CE) |
| `privacidad.html` | Política de privacidad (RGPD) |
| `cookies.html` | Política de cookies |
| `ENTREGA-CLIENTE.md` | Guía de puesta en marcha y datos a configurar |

## Puesta en marcha

Antes de publicar hay que rellenar unos pocos datos (clave de Web3Forms,
datos fiscales y nº de colegiado en las páginas legales, etc.).
Todos los detalles están en **[`ENTREGA-CLIENTE.md`](ENTREGA-CLIENTE.md)**.

## Desarrollo local

```bash
# Cualquier servidor estático sirve. Por ejemplo:
python3 -m http.server 8080
# y abre http://localhost:8080
```
