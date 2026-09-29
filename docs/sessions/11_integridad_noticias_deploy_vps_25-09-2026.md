# Resumen de sesión — Ampliación de noticias de Integridad + deploy VPS

**Fecha:** 25 sep 2026
**Alcance:** Extender la sección "Difusiones y noticias" de `/integridad`
(destacada + grid + archivo colapsable) con 6 noticias nuevas 2026, conservar
las 4 de 2025 en archivo, y desplegar al VPS viejo sin tocar la base del sitio.

---

## 1. Contexto

Continúa de `10_integridad_deploy_vps_07-09-2026.md` (7 sep 2026) y su addendum
(8 sep 2026). La página `/integridad` del VPS (Bulma→Tailwind portada) mostraba
4 noticias hardcodeadas en layout 1 destacada + 3 laterales. Llegaron 6 flyers
nuevos (PNG ~1.5 MB, 16:9) y se necesitaba: las 4 más recientes "dando la cara",
las viejas detrás de un "Ver más noticias", sin romper el resto del sitio.

## 2. Decisiones del usuario (consultadas)

| Pregunta | Decisión |
|---|---|
| Origen de noticias | A mano en el array `noticias` (sin backend) |
| Orden | Recientes primero (índice 0 = más reciente) |
| Layout expandido | Grid mismo estilo que las cards existentes |
| Destino de las 4 viejas | 6 nuevas en cara + 4 viejas en archivo (total 10) |
| Layout de las 6 | Destacada + grid (1 grande + 5) |
| Ortografía | Solo corrección de tildes en títulos de card; nada más |
| Años | Todo 2026 en las nuevas; las 4 viejas conservan 2025 |

## 3. Datos de las noticias (mapeo validado con el usuario)

Los archivos llegaron como `1.png`…`6.png` en
`/home/mauri12/Imágenes/noticias_integridad`, con cruce contenido↔número que NO
coincidía con el orden informado inicialmente. Mapeo final por contenido:

| Fecha | Archivo origen | Título en card |
|---|---|---|
| 09/06/2026 | `1_nueva.png` | FINALIDAD DEL MODELO DE INTEGRIDAD |
| 13/07/2026 | `5_nueva.png` | CUMPLIMIENTO DE LAS FUNCIONES DE UFII* |
| 10/08/2026 | `3_nueva.png` | PRINCIPALES FUNCIONES DE LA UFII |
| 20/08/2026 | `2_nueva.png` | IMPLEMENTACIÓN DEL MODELO DE INTEGRIDAD |
| 01/09/2026 | `6_nueva.png` | PLATAFORMA DE DENUNCIAS DE CORRUPCIÓN |
| 07/09/2026 | `4_nueva.png` | CULTURA DE INTEGRIDAD (destacada) |

*El usuario ajustó este título manualmente durante la sesión (antes
"PANTALLAZO FUNCIONES DE LA UFII"); se respetó su edición final.

Correcciones ortográficas aplicadas solo en títulos: IMPLEMENTACIÓN (tilde en Ó),
CORRUPCIÓN (tilde en Ó). Los flyers finales (`*_nueva.png`) ya traían
"prevención" y "CIUDADANÍA" tildados en la imagen.

## 4. Cambios locales (`src/components/header/integridad.jsx` + assets)

| # | Acción | Detalle |
|---|---|---|
| 1 | Crear 6 imgs | `src/assets/img/integridad-20260609-finalidad.png` … `integridad-20260907-cultura.png` (nomenclatura por fecha para evitar la confusión del `1-6`) |
| 2 | Editar | Imports + 6 objetos al inicio de `noticias`, formato actual `{titulo, fecha: "Fecha de publicación: DD/MM/2026", imagen}` sin `enlace`. Las 4 viejas 2025 intactas al final. Constante `NOTICIAS_CARA_COUNT = 6` |
| 3 | Crear | Componente interno `NoticiaCard` (card pequeña reutilizable, con eslint-disable prop-types como `PrevArrow`) |
| 4 | Editar | Sección Difusiones: destacada (imagen completa `object-contain`, box a altura natural) + 2 laterales + grid de 3 + botón `Ver más noticias (N) ↓ / Ver menos ↑` con `aria-expanded`/`aria-controls="archivo-noticias"` → grid colapsable con las 4 viejas |
| 5 | Modal | Sin cambios (ya era genérico para cualquier noticia) |

### Ajustes de layout (iteración de aprobación)

1. Destacada: `object-cover` + altura fija recortaba la imagen → se cambió a
   `w-full h-auto object-contain` (noticia principal visible completa) y se
   quitó `h-full` para que el box abrace su contenido (sin aire).
2. Laterales descalzaban el borde inferior del box grande. Solución final:
   imágenes de `NoticiaCard` con altura fija `h-36 xl:h-44 shrink-0` y cuerpo
   `flex-1` con "Ver más →" anclado abajo → las 2 laterales reparten exacto el
   alto de la destacada, sin huecos. Las 9 cards chicas quedan uniformes.

## 5. Deploy al VPS

Procedimiento idéntico a `10_integridad_deploy_vps_07-09-2026.md`:

| # | Acción | Detalle |
|---|---|---|
| 1 | Backup | `integridad.jsx.bak-20260925` + `dist_backup.tar.gz` (29 MB) en `/home/ubuntu/backups_muniweb_20260925_1115/` |
| 2 | Copiar | `integridad.jsx` + 6 PNG a `src/assets/img/` (sin tocar tailwind.config, index.html, rutas ni Header/Footer) |
| 3 | Build | `npm run build` (node v24 vía nvm) → OK 9.07s, bundle `index-PN4FG25B.js` |

## 6. Verificación post-deploy

- `/` y `/integridad` → 200; bundle servido e imagen → 200.
- Hashes de las 6 imgs en `dist/` idénticos a los del build local.
- En el bundle servido: `CULTURA DE INTEGRIDAD`, `Ver más noticias`,
  `CUMPLIMIENTO DE LAS FUNCIONES` ✅; `PANTALLAZO` ausente ✅.
- `eslint integridad.jsx` limpio (el `pnpm run lint` global tiene 118 errores
  preexistentes en otros archivos, no tocados).

## 7. Rollback

En `/home/ubuntu/backups_muniweb_20260925_1115/`:
- `integridad.jsx.bak-20260925` (versión con las 4 noticias originales).
- `dist_backup.tar.gz` → restaurar dist anterior + rebuild o descomprimir sobre
  `dist/` → recuperación < 2 min.

## 8. Pendientes / lecciones

- **Verificación visual pendiente del usuario en producción** (Ctrl+Shift+R):
  alineación destacada/laterales, botón Ver más con las 4 viejas, modal en las
  10 noticias, responsive móvil/desktop.
- Las nuevas 2, 3 y 4 llegaron en formato no-16:9 (1448×1086 y 1536×1024) y
  luego se reemplazaron por versiones `*_nueva.png` (corrección de tildes en
  imagen). Si en el futuro se piden cards uniformes 16:9, habría que recortar
  las fuentes antes de importarlas.
- Errores quemados en las imágenes finales que no se corrigen desde código:
  "integridad Pública" con P mayúscula intermedia (flyer implementación).
- Los `1.png`…`6.png` viejos quedaron en `/home/mauri12/Imágenes/noticias_integridad`
  junto a los `*_nueva.png`; el código solo usa las copias descriptivas de
  `src/assets/img/`.
- Las 4 noticias de 2025 quedaron en el archivo con sus títulos originales
  (sin cambios de estilo), incluido "Principales Funciones de la Unidad
  Funcional de Integridad" (a diferencia del nuevo "…DE LA UFII").
