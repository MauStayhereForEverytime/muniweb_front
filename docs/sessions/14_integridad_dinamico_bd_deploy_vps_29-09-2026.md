# Plan de sesión — Integridad dinámico (carrusel + noticias con video/galería/textos) en BD + deploy VPS

**Fecha:** 29 sep 2026
**Alcance:** Migrar el carrusel hero y el bloque "Difusiones y noticias" de `/integridad` a la BD del backend Django (video subido, galería de varias imágenes, textos descriptivos), con CRUD desde el dashboard admin, sembrado del contenido actual y reemplazo del sitio del VPS (front + back). El resto de la página queda estático.

---

## 1. Contexto

La página `/integridad` vive en `src/components/header/integridad.jsx` con **todo el contenido hardcodeado** (arrays de módulo: `sliderImages`, `noticias`, `data` de normativas, `ufiiFunciones`, `conceptos`, etc.). Las últimas sesiones (`10`→`13` de `docs/sessions/`) fueron actualizaciones a mano de ese array + build + deploy al proyecto viejo del VPS: trazables en MDs, pero cada noticia nueva implica tocar código, compilar y publicar.

Se pidió actualizar **solo el apartado de integridad** (aunque existe la posibilidad de migrar el sitio completo del VPS). El contenido de las noticias ya soporta en el front lo que se quiere gestionar: video, galería de imágenes y párrafos de texto (p. ej. la noticia "Ética e Integridad" con 6 fotos y 4 párrafos, y el flyer `src/assets/img/integridad.jpg` como ejemplo de contenido descriptivo que nunca se pensó editable).

## 2. Decisiones del usuario (consultadas)

| Pregunta | Decisión |
|---|---|
| "Tratar integridad como estadito" | **Estático**: la página se queda fija en sus textos; solo pasan a BD el carrusel y las noticias |
| Alcance editable | **Carrusel hero de integridad + "Difusiones y noticias"** |
| Destino del deploy | **Reemplazar el sitio del VPS (front + back)**; el back debe soportar todos los tipos de datos de integridad (videos, imágenes, varias imágenes) como aguanta hoy el front viejo |
| Sembrado de datos | **Solo noticias y el carrusel** de inicio de integridad |
| Servicio de video | **Desde el backend** (media Django, `FileField`); sin fallback a `public/videos/` |

## 3. Alcance

### Pasa a BD (editable desde el dashboard)

| Contenido | Modelo | Campos |
|---|---|---|
| Carrusel hero | `IntegridadSlider` | imagen, orden, estado |
| Noticias (12 actuales) | `IntegridadNews` | título, fecha, portada, **video subido**, enlace externo, **párrafos de texto**, orden, estado |
| Galería por noticia | `IntegridadNewsImage` | FK→noticia, imagen, orden ← **"varias imágenes"** |

### Se queda estático (hardcoded en `integridad.jsx`)

Hero caption, "Integridad pública" (Función + Objetivos), "El modelo en 4 ideas", las 13 funciones UFII, la tabla de Normativas (PDFs) y "Programa de integridad".

## 4. Arquitectura (muniweb_back)

Principio: `public/videos/` era un workaround estático del front (asset del bundle); el video pasa a ser **media gestionado**, igual que las imágenes (`News.new_txt_urlimage`, models.py:235), con su propio validador.

```
[Admin] IntegridadNewsAdmin.jsx → pickValidVideoFile/pickValidImageFile (UX)
   │  FormData (JWT, multipart)  ← integridadService.js / apiClient { requiresAuth: true }
   ▼
[views.py] @api_view + MultiPartParser (patrón add_news/update_news)
   ▼
[serializers.py] FileField(use_url=False, validators=[...]) + galería anidada en lectura
   ▼
[validators.py] validate_video_file NUEVO (ext ↔ MIME ↔ magic bytes ↔ máx 50 MB)
   ▼
[models.py] IntegridadNews.inw_txt_video = FileField(upload_to='integridad/videos/')
            save() → sanitize_html · delete() → limpia archivos huérfanos
   ▼
[Storage] MEDIA_ROOT/integridad/{slider,news,videos,gallery}/
[Servir]  DEBUG: static(MEDIA_URL) · Producción: nginx /media/ (+ client_max_body_size, byte-ranges)
   ▼
[Front público] GET /api/integridad/news → mediaUrl('integridad/videos/x.mp4') → <video>
```

Rutas CRUD (GET públicos `AllowAny`; escrituras `IsAuthenticated` por defecto):

- `GET /api/integridad/slider` · `POST /integridad/slider/add` · `PUT /integridad/slider/edit/<pk>` · `DELETE /integridad/slider/delete/<pk>`
- `GET /api/integridad/news` · `GET /api/integridad/news/<id>/` · `POST /integridad/news/add` · `PUT /integridad/news/<pk>/edit/` · `DELETE /integridad/news/<pk>/delete/`
- Galería: `POST /integridad/news/<pk>/images/add` (varios archivos) · `DELETE /integridad/news/images/delete/<pk>`

Decisiones de diseño:

1. Subcarpeta por tipo (`integridad/videos/`, `integridad/gallery/`, `integridad/news/`, `integridad/slider/`) — patrón actual (`images/`, `news/`, `innovation/`).
2. Validación doble: `pickValidVideoFile` en el front (UX) + `validate_video_file` en el back (autoridad; magic bytes anti-polyglot).
3. Path bare en la API (`use_url=False`), URL absoluta solo en el front vía `mediaUrl` — mismo contrato que `NewsSerializer`.
4. `inw_txt_enlace` convive con el archivo subido ("Abrir video en otra pestaña" + respaldo si el DNS interno rompe el subdominio API).
5. Update con "archivo vacío = conservar el anterior" (pop de claves vacías antes de validar).
6. JSON DRF limpio en los endpoints nuevos (no el formato legacy `serialize('json')` de `/api/news/`).
7. Párrafos en `TextField` con separador de línea en blanco (sin JSONField → compatible MySQL prod).

## 5. Fases de implementación

### Fase 1 — Backend (`muniweb_back`)
1. `validators.py`: `validate_video_file`.
2. `models.py`: `IntegridadSlider`, `IntegridadNews`, `IntegridadNewsImage` (convención prefijo-por-tabla, `Meta.db_table='muniweb_*'`, triple datetime, soft-delete).
3. `serializers.py`: 3 serializers (galería anidada en lectura).
4. `views.py` + `urls.py`: endpoints del bloque anterior.
5. Migración `0009_*` + management command **`seed_integridad`** (idempotente): copia a media/ las 2 imágenes del carrusel, las 12 noticias (portadas, galería de 6, 4 párrafos, enlaces) y el video UFII (`public/videos/` → `media/integridad/videos/`).

### Fase 2 — Frontend: servicios + admin (`muniweb_front`)
1. `src/services/integridadService.js` (`mediaUrl`, CRUD FormData con `instanceof File`, `addGalleryImages`/`deleteGalleryImage`).
2. `src/utils/validateVideo.js` (`pickValidVideoFile`).
3. `src/components/administrable/integridad/IntegridadNewsAdmin.jsx` (patrón `NewsAdmin.jsx` + galería multi-imagen, subida/preview de video, textarea de párrafos, badge de dimensiones, modales, estado ACTIVO/INACTIVO).
4. `src/components/administrable/integridad/IntegridadSliderAdmin.jsx` (CRUD carrusel con orden y preview).
5. SubMenu "Integridad" en `menuData` de `src/pages/Dashboard.jsx`.

### Fase 3 — Página pública `/integridad`
- `sliderImages` (línea 228) y `noticias` (268–347) → fetch de la API con **fallback** al array estático si falla; mapeo a la forma actual (`fecha: "Fecha de publicación: DD/MM/YYYY"`, `texto` = párrafos, `video`/`imagen`/`imagenes` vía `mediaUrl`). `NOTICIAS_CARA_COUNT = 8` se mantiene.
- `MediaPreview`/`NoticiaCard`/modal sin cambios funcionales (ya soportan todo). Conserva `#t=0.1` en la miniatura del video.

### Fase 4 — Deploy VPS (front + back)
1. **Back** (`api.muniweb.munimaynas.gob.pe`, MySQL): backup → deploy → `migrate` + `seed_integridad` → nginx `client_max_body_size 100m` + `/media/` con byte-ranges → **CORS: `https://muniweb.munimaynas.gob.pe`** en `CORS_ORIGIN_WHITELIST` (hoy solo localhost) → verificar DNS limpio del subdominio API.
2. **Front** (`muniweb.munimaynas.gob.pe`, hoy `muniweb2025`): **gate de paridad** sitio viejo vs front nuevo (confirmar antes del cutover) → backup dist+nginx → `pnpm run build` → reemplazar root nginx.
3. **Verificación**: `/integridad` 200; carrusel + 12 noticias desde API; modal con video/galería/párrafos; CRUD desde dashboard; subida de video de prueba con seek.
4. **Rollback**: `dist_backup.tar.gz` (<2 min); back aditivo (endpoints nuevos no tocan tablas existentes).

## 6. Riesgos

- El cutover del front publica **todos** los módulos del front nuevo (no solo integridad) → de ahí el gate de paridad.
- Video máx 50 MB exige `client_max_body_size` en nginx (si no, 413).
- DNS interno del apex con A records rotos afectaba recursos embebidos en red interna (sesión 12); verificar el subdominio API antes del deploy.

## 7. Pendientes

- Ejecutar Fases 1–3 en local (backend + admin + página) con verificación (`manage.py check`, `pnpm run build`, `pnpm run lint`).
- Gate de paridad VPS → confirmación del usuario → Fase 4.
- Verificación visual pendiente de las sesiones 11–13 en producción.

## 8. Convención de nombres de `docs/sessions/` (aplicada en esta sesión)

`NN_tema_en_minúsculas_dd-mm-AAAA.md` — número de 2 dígitos por orden cronológico **por repo** (cada repo tiene su secuencia), tema redactado como estaba (sin `SESSION_`, en minúsculas), fecha al final (fecha interna de la sesión; si el MD no la tiene, fecha de alta en git). Los MD vivientes (`01_session_*`, `09_seguridad_pendientes_*`) conservan número estable; si se actualizan solo se refresca el sufijo de fecha.

Se renombraron los 13 MD del front (`01`–`13`) y los 3 del back (`01`–`03`) con `git mv`, y se actualizaron todas las referencias cruzadas (AGENTS.md y CHANGELOG.md de ambos repos, skill `muniweb-fullstack`, títulos H1 y menciones entre sesiones, comentario de `muniweb_backend/test.py`).
