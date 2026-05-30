# Clínica Dental María Luisa — Guía de puesta en marcha

Web lista para producción. Antes de publicarla solo hay que **rellenar unos
pocos datos** que solo tiene la clínica. Todos están marcados en el código y,
en las páginas legales, resaltados en amarillo.

---

## ✅ Lo que YA está hecho y funcionando

- Diseño completo y responsive (móvil, tablet, escritorio).
- Formularios de cita conectados a **Web3Forms** (recepción por email, sin servidor).
- Banner de cookies conforme al RGPD: Google Analytics **solo** se carga si el usuario acepta.
- Páginas legales: **Aviso Legal**, **Privacidad** y **Cookies** (LSSI-CE / RGPD).
- Asistente virtual con respuestas automáticas (FAQ) integrado.
- SEO técnico: metadatos, Open Graph, datos estructurados Schema.org `Dentist`.
- Favicon incluido.

---

## 🔧 Pendiente de rellenar antes de publicar

### 1. Recibir los leads del formulario (5 min) — IMPRESCINDIBLE
1. Entra en **https://web3forms.com** e indica el email donde la clínica quiere recibir las citas.
2. Copia la **Access Key** que te dan.
3. En `index.html`, busca `web3formsKey` y pega la clave:
   ```js
   web3formsKey: 'aquí-tu-clave',
   ```
   > Mientras no se ponga, la web funciona en **modo demo**: el formulario
   > muestra el mensaje de éxito pero no envía nada todavía.

### 2. Datos legales (obligatorio en España)
Edita y sustituye los campos `[ENTRE CORCHETES]` en:
- `aviso-legal.html`
- `privacidad.html`
- `cookies.html`

Datos necesarios: nombre fiscal / razón social, NIF/CIF, email de contacto,
**nº de colegiado del COEM**, proveedor de hosting y la fecha.

### 3. Nº de colegiado en el pie de página
En `index.html`, busca `Nº Col. XXXXX` y pon el número real
(es un **requisito legal** para clínicas dentales).

### 4. Google Analytics (opcional)
Si se quiere medir visitas: en `index.html`, sustituye `G-XXXXXXXXXX`
por el ID real de Google Analytics 4.

### 5. Contenido real (recomendado, mejora la conversión)
- **Fotos propias** de la clínica, la doctora y casos antes/después
  (estos últimos requieren **consentimiento firmado** del paciente).
  Sustituye las URLs de `images.unsplash.com` por las fotos reales.
- **Reseñas reales** de Google (las actuales son de ejemplo).
- **Imagen `og.jpg`** (1200×630 px) para que se vea bien al compartir en WhatsApp/redes.

### 6. Mapa
El mapa de Google Maps embebido funciona, pero para mayor fiabilidad puede
sustituirse por un embed con API Key o enlazar al perfil de Google Business.

---

## 🚀 Publicar la web
Es un sitio estático (HTML/CSS/JS), así que se puede alojar en cualquier
servicio: **Netlify, Vercel, GitHub Pages, Hostinger, etc.** Solo hay que subir
los archivos y apuntar el dominio. Recuerda activar el **certificado SSL (HTTPS)**.

---

## Archivos del proyecto
| Archivo | Contenido |
|---|---|
| `index.html` | Web principal (todo el diseño y la lógica) |
| `aviso-legal.html` | Aviso legal (LSSI-CE) |
| `privacidad.html` | Política de privacidad (RGPD) |
| `cookies.html` | Política de cookies |
| `ENTREGA-CLIENTE.md` | Esta guía |
