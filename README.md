# 🚙 Gigi Colinas — Drive the CV · Santana Cars

Web interactiva de candidatura: un CV que no se lee, **se conduce**.

---

## 📋 ¿Qué es este proyecto técnicamente?

**HTML + CSS + JavaScript puro (vanilla).** No usa React, ni Next.js, ni ningún framework.
Todo vive en **un solo archivo** (`index.html`) con las imágenes incrustadas dentro.

Esto significa: **no hay que compilar nada, no hay que instalar nada, no hace falta terminal.**
Se sube tal cual y funciona.

## 📁 Archivos del proyecto

| Archivo | Qué es |
|---|---|
| `index.html` | Toda la web (juego, imágenes, textos) |
| `og.jpg` | Imagen que aparece al compartir el enlace en WhatsApp/LinkedIn |
| `favicon.svg` | Icono de la pestaña del navegador |
| `robots.txt` | Permite a Google indexar la web |
| `sitemap.xml` | Mapa del sitio para Google |
| `vercel.json` | Configuración mínima de Vercel |
| `.gitignore` | Archivo estándar de GitHub (no lo toques) |
| `README.md` | Este documento |

---

# 🚀 PUBLICAR LA WEB (sin terminal, solo con el navegador)

## PASO 1 — Crear cuenta en GitHub

1. Entra en **https://github.com/signup**
2. Regístrate con tu email (gratis).

## PASO 2 — Crear el repositorio

1. Arriba a la derecha, pulsa el **+** → **"New repository"**.
2. **Repository name:** `gigi-santana-cv`
3. Marca **Public**.
4. Pulsa el botón verde **"Create repository"**.

## PASO 3 — Subir los archivos (arrastrando, sin terminal)

1. En la página que aparece, pulsa el enlace **"uploading an existing file"**.
2. **Arrastra TODOS los archivos de esta carpeta** a la ventana
   (index.html, og.jpg, favicon.svg, robots.txt, sitemap.xml, vercel.json, README.md).
   ⚠️ El `.gitignore` puede que no lo veas en tu ordenador (es un archivo oculto); no pasa nada si no lo subes.
3. Abajo, pulsa el botón verde **"Commit changes"**.
4. Espera a que termine (el index.html pesa ~1,5 MB, tarda unos segundos).

## PASO 4 — Crear cuenta en Vercel y desplegar

1. Entra en **https://vercel.com/signup**
2. Pulsa **"Continue with GitHub"** (así Vercel ve tus repositorios).
3. Una vez dentro: **"Add New…" → "Project"**.
4. Busca `gigi-santana-cv` en la lista y pulsa **"Import"**.
5. En la pantalla de configuración **NO cambies nada**
   (Framework Preset debe decir **"Other"** — correcto para HTML puro).
6. Pulsa **"Deploy"**.
7. En ~30 segundos verás confeti 🎉 y tu web estará viva en una dirección tipo:
   **https://gigi-santana-cv.vercel.app**

✅ **Ya está publicada.** Ese enlace ya lo puedes enviar.

## PASO 5 — Conectar tu dominio propio

1. En Vercel, entra en tu proyecto → pestaña **"Settings"** → **"Domains"**.
2. Escribe tu dominio (ej. `gigicolinas.com`) y pulsa **"Add"**.
3. Vercel te mostrará qué poner en tu proveedor de dominio (GoDaddy, Namecheap, IONOS…):
   - Si usas el dominio "a pelo" (`gigicolinas.com`): crea un registro **A** apuntando a **76.76.21.21**
   - Si usas `www.gigicolinas.com`: crea un registro **CNAME** apuntando a **cname.vercel-dns.com**
4. En tu proveedor de dominio busca la sección **"DNS"** o **"Gestionar DNS"**, añade ese registro y guarda.
5. Espera entre 5 minutos y 24 horas (normalmente minutos). Vercel pondrá un ✓ verde cuando esté activo.
   El certificado HTTPS (candado) se genera solo, gratis.

## 🔁 Cómo actualizar la web en el futuro

1. Ve a tu repositorio en GitHub → pulsa sobre `index.html` → icono del **lápiz** ✏️ (editar)
   — o **"Add file → Upload files"** para reemplazarlo por una versión nueva.
2. Haz el cambio → **"Commit changes"**.
3. **Vercel redespliega solo** en menos de un minuto. No tienes que hacer nada más.

---

# ⚙️ PERSONALIZACIÓN — Placeholders

Dentro de `index.html`, al principio del todo, hay un bloque llamado **⚙️ CONFIGURACIÓN**
con la lista de todo lo editable. Para editar desde GitHub: abre `index.html` → lápiz ✏️ →
usa **Ctrl+F** (Cmd+F en Mac) para buscar cada valor:

| Qué | Busca esto | Cámbialo por |
|---|---|---|
| **[1] Email** | `gigicolinas@gmail.com` | Tu email (aparece varias veces) |
| **[2] WhatsApp** | `34630257109` | Código de país + número, sin `+` ni espacios |
| **[3] LinkedIn** | `linkedin.com/in/ggcolinas` | Tu URL de LinkedIn |
| **[4] Dominio (SEO)** | `TU-DOMINIO.com` | Tu dominio real (aparece 4 veces en las metas) |
| **[5] Google Analytics** | `G-XXXXXXXXXX` | Tu ID de GA4 (ver abajo) |
| **[6] Formspree** | `TU_ID_FORMSPREE` | Tu ID de Formspree (ver abajo) |

### [5] Activar Google Analytics
1. Entra en **https://analytics.google.com** → crea una propiedad **GA4** para tu dominio.
2. Copia el **ID de medición** (empieza por `G-`).
3. En `index.html`, busca `GOOGLE ANALYTICS`: verás un bloque comentado al final del `<head>`.
4. Sustituye `G-XXXXXXXXXX` (aparece 2 veces) por tu ID y **borra las marcas de comentario**
   `<!--` y `-->` que envuelven el bloque, dejando solo los dos `<script>`.

### [6] Activar el formulario de contacto (Formspree)
1. Crea una cuenta gratis en **https://formspree.io** → **New form** → copia el ID (8 caracteres).
2. En `index.html`, busca `FORMSPREE`: hay un formulario ya hecho, comentado, dentro del "Classic CV".
3. Sustituye `TU_ID_FORMSPREE` por tu ID y borra las marcas de comentario que lo envuelven.
4. Los mensajes te llegarán a tu email automáticamente.

---

# ✅ Ya incluido de serie

- **Responsive**: probado para móvil (control táctil del coche), tablet y escritorio.
- **SEO básico**: título, meta description, canonical, Open Graph (imagen al compartir
  en WhatsApp/LinkedIn), Twitter card, favicon, robots.txt y sitemap.xml.
- **HTTPS**: Vercel lo activa automáticamente.

# 🆘 Problemas frecuentes

| Problema | Solución |
|---|---|
| GitHub no me deja subir el archivo | El límite web de GitHub es 25 MB; `index.html` pesa ~1,5 MB, entra de sobra. Reintenta con buena conexión. |
| Vercel muestra 404 | Comprueba que el archivo se llama exactamente `index.html` (minúsculas) y está en la raíz del repositorio, no dentro de una carpeta. |
| El dominio no funciona | Los DNS pueden tardar hasta 24 h. Comprueba en Vercel → Domains que el registro esté en verde. |
| Quiero cambiar una foto o texto | Escríbelo en el chat de Claude: se genera un `index.html` nuevo y lo reemplazas en GitHub (Add file → Upload). |

# 🅱️ Alternativa aún más rápida (sin GitHub): Netlify Drop

Si solo quieres probar: entra en **https://app.netlify.com/drop** y **arrastra esta carpeta entera**.
En 10 segundos tienes una URL pública. (Para dominio propio y actualizaciones cómodas,
recomiendo el camino GitHub + Vercel de arriba.)

---

*Hecho con Claude · «El origen solo se entiende desde el movimiento.»*
