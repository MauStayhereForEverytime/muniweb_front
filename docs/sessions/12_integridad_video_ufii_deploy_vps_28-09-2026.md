# Resumen de sesión — Video UFII en noticias de Integridad + deploy VPS

**Fecha:** 28 sep 2026
**Alcance:** Agregar la noticia "CREACIÓN DE LA UNIDAD FUNCIONAL DE INTEGRIDAD
INSTITUCIONAL (UFII)" (28/09/2026) con video en "Difusiones y noticias" de
`/integridad`, soporte de video en cards/modal, y deploy al VPS viejo.

---

## 1. Contexto

Continúa de `11_integridad_noticias_deploy_vps_25-09-2026.md` (25 sep 2026). Llegó el
video oficial de creación de la UFII:
`https://munimaynas.gob.pe/DOCUMENTOS_VARIOS/VIDEO-UFII-28-09-26.mp4`
(mp4 vertical 1:26, 10.4 MB). Pedido: publicarlo como noticia del 28/09/2026
manteniendo visibles las 6 noticias 2026 existentes.

## 2. Decisiones del usuario (consultadas)

| Pregunta | Decisión |
|---|---|
| Título | "CREACIÓN DE LA UNIDAD FUNCIONAL DE INTEGRIDAD INSTITUCIONAL (UFII)" |
| Visibles en cara | 7 (video + las 6 de 2026); las 4 de 2025 en archivo |
| Reproducción | Player HTML5 embebido en el modal + link "Abrir video en otra pestaña" |
| Miniatura | Primer frame del video (sin imagen poster) |
| Autoplay | Solo en el popup (con audio); la tarjeta queda estática |

## 3. Hallazgo: el video no cargaba incrustado

- Síntoma: `<video>` en negro con 0:00 (ni metadatos); en pestaña directa sí
  reproducía. Consola: `net::ERR_CERT_COMMON_NAME_INVALID`.
- Causa: el DNS **interno** devuelve 3 IPs para `munimaynas.gob.pe`:
  `100.58.2.135` (cert OK, sirve el video), `192.99.201.56` (certificado de
  `mail.munimaynas.gob.pe`), `192.168.1.6` (sin TLS). El DNS público (8.8.8.8)
  solo devuelve `100.58.2.135`. El navegador elige IP por ruleta y, al ser un
  subrecurso, no ofrece "avanzar" con cert inválido → fallo silencioso.
- Solución: servir el mp4 como asset estático del frontend (`public/videos/`),
  mismo origen → sin DNS/TLS de por medio. El link canónico se conserva en el
  botón del modal ("Abrir video en otra pestaña →").
- ⚠️ **Pendiente infraestructura:** limpiar los 2 registros A rotos del DNS
  interno (afecta a cualquier recurso del dominio en la red interna).

## 4. Cambios locales (`src/components/header/integridad.jsx` + `public/`)

| # | Acción | Detalle |
|---|---|---|
| 1 | Crear | `public/videos/VIDEO-UFII-28-09-26.mp4` (10.4 MB, md5 `3666e0cbd36b85fdb14b4b6c82043afb`) |
| 2 | Editar | `noticias`: item nuevo en índice 0 con `video: "/videos/…"` + `enlace` (URL canónica). `NOTICIAS_CARA_COUNT = 7` (video + 6 de 2026 en cara; 4 de 2025 en archivo) |
| 3 | Editar | Componente interno `MediaPreview`: miniatura con `<video muted playsInline preload="metadata">` + badge play (o `<img>` si hay `imagen`); usado por `NoticiaCard` y la destacada |
| 4 | Editar | Modal: si hay `video` → `<video controls autoPlay playsInline>` (altura fija `h-55vh`, arranque solo con audio); footer con "Abrir video en otra pestaña →" → URL canónica |

Detalle técnico: el fragmento `#t=0.1` en el `src` obliga a Chromium a pintar el
primer frame (sin él, `preload="metadata"` deja la miniatura en negro).

## 5. Deploy al VPS (procedimiento idéntico a 25 sep)

| # | Acción | Detalle |
|---|---|---|
| 1 | Backup | `/home/ubuntu/backups_muniweb_20260928_1151/` → `integridad.jsx.bak-20260928` (44 KB) + `dist_backup.tar.gz` (38 MB) |
| 2 | Copiar | `integridad.jsx` → `src/components/header/` + `public/videos/VIDEO-UFII-28-09-26.mp4` (md5 idéntico al local); sin tocar tailwind.config, index.html, rutas ni Header/Footer |
| 3 | Build | `npm run build` (node v24.18.0 vía nvm) → OK 8.83s, bundle `index-C02MO5_j.js` |

## 6. Verificación post-deploy (curl producción)

- `/` y `/integridad` → **200**.
- `/videos/VIDEO-UFII-28-09-26.mp4` → **200**, `content-type: video/mp4`,
  `content-length: 10431020` ✔.
- Bundle servido contiene: título de la noticia, `Fecha de publicación:
  28/09/2026`, `VIDEO-UFII-28-09-26.mp4`, `Abrir video en otra pestaña` ✔.
- Noticias previas intactas: `CULTURA DE INTEGRIDAD`, `Ver más noticias` ✔.

## 7. Rollback

En `/home/ubuntu/backups_muniweb_20260928_1151/`:
- `integridad.jsx.bak-20260928` → restaurar + rebuild, o
- `dist_backup.tar.gz` → descomprimir sobre `dist/` → recuperación < 2 min.

## 8. Pendientes / lecciones

- **Verificación visual pendiente del usuario** (Ctrl+Shift+R): miniatura con
  primer frame, modal con autoplay+audio, responsive del modal vertical.
- El mp4 queda duplicado (origen `DOCUMENTOS_VARIOS/` + copia `public/videos/`);
  si actualizan el video hay que reemplazar ambos.
- `MediaPreview` es genérico: noticias con `imagen` siguen igual; una noticia con
  `video` puede convivir con `enlace` (botón externo) en el modal.
- Nota DNS: `--resolve munimaynas.gob.pe:443:100.58.2.135` sirvió para verificar
  desde la red interna mientras el DNS esté sucio.
