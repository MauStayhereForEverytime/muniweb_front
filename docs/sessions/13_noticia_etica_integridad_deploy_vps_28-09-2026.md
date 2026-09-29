# Resumen de sesión — Noticia "Ética e Integridad en la Función Pública" + galería + deploy VPS

**Fecha:** 28 sep 2026
**Alcance:** Agregar la noticia "MAYNAS IMPULSA UNA CULTURA DE ÉTICA E
INTEGRIDAD EN LA FUNCIÓN PÚBLICA" (28/09/2026) como card destacada en
"Difusiones y noticias" de `/integridad`, con galería de 6 fotos y texto largo
en el modal, y deploy al VPS viejo.

---

## 1. Contexto

Continúa de `12_integridad_video_ufii_deploy_vps_28-09-2026.md` (28 sep 2026, video
UFII). El mismo día llegó la noticia de la jornada de capacitación "Ética e
Integridad en la Función Pública" con 6 fotos del evento. Pedido: publicarla
como la noticia **más notoria** (card destacada, por delante del video UFII que
también es del 28/09) y pasar de 7 a **8 cards visibles**.

## 2. Decisiones del usuario (consultadas)

| Pregunta | Decisión |
|---|---|
| Texto largo (4 párrafos) | En el modal al hacer clic ("Ver más"); la card muestra título + fecha + foto |
| Formato de fecha | `"Fecha de publicación: 28/09/2026"` (igual que las demás cards) |
| Orden | Nueva noticia en índice 0 (destacada); video UFII pasa a 2.ª card |
| Visibles en cara | 8 (noticia nueva + video + 6 de 2026); las 4 de 2025 siguen en archivo |
| Nombres de imágenes | `news_alcaldesa-01.jpg` … `news_alcaldesa-06.jpg` |
| Imagen principal de la card | `main.jpeg` de `~/Documentos/fotos_alcaldesa` |
| Deploy | Sí, al VPS como en sesiones anteriores |

## 3. Imágenes del evento

Llegaron como 6 adjuntos JPEG (WhatsApp, 1280×853) en el chat y también en
`/home/mauri12/Documentos/fotos_alcaldesa/` (`main.jpeg` + `1.jpeg`…`5.jpeg`).
Los adjuntos del chat se extrajeron desde `~/.local/share/opencode/opencode.db`
(tabla `part`, data-URLs base64) solo para verificación; la fuente final fue la
carpeta del usuario. Comparación RMS: las 6 son fotos distintas (sin duplicados).
La 7.ª parte adjunta era `integridad.jpg` (md5 idéntico al repo) → descartada.

| Destino (`src/assets/img/`) | Origen | Rol |
|---|---|---|
| `news_alcaldesa-01.jpg` | `main.jpeg` | Miniatura de card + 1.ª foto de galería |
| `news_alcaldesa-02.jpg` … `-06.jpg` | `1.jpeg` … `5.jpeg` | Galería (posiciones 2-6) |

## 4. Cambios locales (`src/components/header/integridad.jsx` + assets)

| # | Acción | Detalle |
|---|---|---|
| 1 | Crear 6 imgs | `news_alcaldesa-01.jpg` … `news_alcaldesa-06.jpg` (JPEG 1280×853) |
| 2 | Editar | Imports + objeto nuevo al inicio de `noticias`: `{titulo, fecha, imagen (01), imagenes: [01..06], texto: [4 párrafos]}` sin `enlace`. El video UFII queda en índice 1 |
| 3 | Editar | `NOTICIAS_CARA_COUNT = 7` → `8` (12 noticias: 8 en cara + 4 de 2025 en archivo) |
| 4 | Editar | Modal: nuevo campo `texto` (4 párrafos bajo la fecha) + galería cuando hay `imagenes`: prev/next (`FaChevronLeft/Right`), contador "n/6", flechas ←/→ del teclado. `galleryIndex` se resetea al abrir/cerrar. Noticias con `imagen`/`video` simples quedan sin cambios |
| 5 | Sin cambios | `MediaPreview`, `NoticiaCard`, layout destacada + 2 laterales + grid + archivo colapsable |

## 5. Deploy al VPS (procedimiento idéntico a sesiones previas)

VPS: `ubuntu@100.58.2.135` (`ssh -i ~/.ssh/Credenciales-Aplicaciones-Nueva.pem`).
Base: `/home/munimaynas/muniweb.munimaynas.gob.pe/muniweb2025`.

| # | Acción | Detalle |
|---|---|---|
| 1 | Backup | `/home/ubuntu/backups_muniweb_20260928_1648/` → `integridad.jsx.bak-20260928-v2` (46 KB) + `dist_backup.tar.gz` (48 MB) |
| 2 | Copiar | `integridad.jsx` + 6 `news_alcaldesa-*.jpg` (md5 idénticos al local verificados); sin tocar tailwind.config, index.html, rutas ni Header/Footer |
| 3 | Build | `npm run build` (node v24.18.0 vía nvm) → OK 9.08s, bundle `index-BMU2Ui6U.js` |

## 6. Verificación post-deploy (curl producción)

- `/` y `/integridad` → **200**.
- Bundle servido `index-BMU2Ui6U.js` contiene: título de la noticia, ponencia
  de la Dra. Mery Lidia Aliaga Rezza y referencias `news_alcaldesa` ✔.
- `/assets/news_alcaldesa-01-66N8TE2F.jpg` y `-06-B4dL3d7d.jpg` → **200**
  `image/jpeg` con tamaño correcto (87 322 / 136 801 bytes) ✔.
- Build local previo: `pnpm run lint` sin errores en `integridad.jsx` (los
  demás son preexistentes) + `pnpm run build` ✓.

## 7. Rollback

En `/home/ubuntu/backups_muniweb_20260928_1648/`:
- `integridad.jsx.bak-20260928-v2` → restaurar sobre
  `src/components/header/` + rebuild, o
- `dist_backup.tar.gz` → descomprimir sobre `dist/` → recuperación < 2 min.

## 8. Pendientes / lecciones

- **Verificación visual pendiente del usuario** (Ctrl+Shift+R): destacada con la
  foto principal, modal con galería (flechas/teclado + contador) y los 4
  párrafos; video UFII visible como 2.ª card.
- Campos nuevos opcionales en `noticias`: `imagenes` (galería del modal) y
  `texto` (array de párrafos); retrocompatibles con las noticias antiguas.
- Las 6 fotos del evento quedan duplicadas (WhatsApp/carpeta del usuario +
  `src/assets/img/`); si se reemplazan, actualizar también el array `imagenes`.
- Los adjuntos del chat se pueden recuperar de `opencode.db` (tabla `part`,
  `json_extract(data,'$.url')` con data-URLs base64) si se pierden los archivos.
