# Resumen de sesión — Deploy de Integridad modernizada al VPS (sitio viejo)

**Fecha:** 7 sep 2026
**Alcance:** Portar el diseño validado de `src/components/header/integridad.jsx` (local, Tailwind, ver `06_integridad_modernizacion_24-08-2026.md`) al proyecto antiguo que corre en el VPS (Bulma), publicando solo esa página sin tumbar el sitio, con rollback disponible.

---

## 1. Contexto

El sitio en producción (`https://muniweb.munimaynas.gob.pe`) lo sirve el proyecto viejo en el VPS:

```
VPS: ubuntu@100.58.2.135  (ssh -i ~/.ssh/Credenciales-Aplicaciones-Nueva.pem)
Base: /home/munimaynas/muniweb.munimaynas.gob.pe/muniweb2025
Servido por: nginx → root dist/ (SPA, try_files → index.html). Deploy = `npm run build`
```

El objetivo: reemplazar la página `/integridad` del VPS (versión Bulma con el link caído del COMPROMISO) por la versión local (Tailwind, content validado con el link corregido), manteniendo Header/Footer del sitio viejo y sin tocar el resto.

## 2. Descubrimientos clave (exploración SSH solo-lectura)

- El VPS **ya tenía Tailwind 3.4.13 activo** (`index.css` con `@tailwind`, postcss OK) pero su `tailwind.config.js` no tenía los colores `maynas-*` ni `font-display`.
- `react-icons`, `react-slick` y `slick-carousel` ya instalados → **cero dependencias nuevas**.
- Los 8 assets de imagen y 14 PDFs referenciados ya existen en el VPS con los mismos nombres.
- La ruta `/integridad` ya existe en `src/routes.jsx` y el link del menú en `src/components/header/Municipalidad.jsx:56` → no se tocó nada de navegación.
- `Home.jsx` del VPS ya usa el offset `pt-20 md:pt-36` → el header fijo del sitio viejo se compensa con las mismas clases del diseño local.
- `nginx` sirve `dist/` directamente (config en `/etc/nginx/sites-enabled/muniweb.munimaynas.gob.pe`).
- ⚠️ Riesgo detectado: el `src` del VPS tenía cambios sin compilar desde ~ago-2025 (Logos.jsx, Innovation, EstructuraFuncional, rutas `/compromiso` y `/boletin`). Un build publica TODO el src.
- Ubuntu tenía permisos ACL de escritura en todo lo necesario (propietario real: usuario `munimaynas`).

## 3. Decisiones del usuario (consultadas)

| Pregunta | Decisión |
|---|---|
| Build compila todo el src (publica cambios pendientes de otros módulos) | **Build completo con backup** |
| Tipografía: Public Sans global cambiaría todo el sitio | **Solo dentro de integridad** (encapsulada con inline style en el wrapper) |
| Google Fonts (Archivo + Public Sans) en `index.html` del VPS | **Sí, agregarlos** |
| Chat Tawk.to (activo en local, comentado en VPS) | **Dejar como está** |

## 4. Cambios ejecutados en el VPS

| # | Acción | Archivo |
|---|---|---|
| 0a | Backup `.bak` | `integridad.jsx`, `tailwind.config.js`, `index.html` |
| 0b | Backup tar.gz | `dist/` → `/home/ubuntu/backups_muniweb_20260907_1145/dist_backup.tar.gz` (45 MB) |
| 1a | Editar (aditivo) | `tailwind.config.js`: + `colors.maynas` + `fontFamily.display` (sin tocar `sans` global) |
| 1b | Editar (aditivo) | `index.html`: + preconnects y `<link>` de Google Fonts (Archivo 500–900, Public Sans 300–700) |
| 2a | Crear | `src/components/home/SectionHeader.jsx` (copia del local) |
| 2b | Crear | `src/components/home/carrousel/home-carousel.css` (copia del local) |
| 3 | Sobrescribir | `src/components/header/integridad.jsx` ← versión local (873→878 líneas) con: sin imports de `integridad.css`/`bulma-scoped.css` (los archivos quedan; `boletin.jsx` sigue usando `bulma-scoped.css`), Public Sans encapsulada vía inline style en el div raíz, data validada con link corregido |
| 4 | Build | `npm run build` (node v24 vía nvm) → OK en 7.76s, bundle nuevo `index-DxMCPAhV.js` |

## 5. Verificación post-deploy (curl en producción)

- `/` y `/integridad` → **200**; bundle JS y CSS nuevos → **200**.
- Assets de integridad presentes en `dist/assets/` (integridad-*.jpg/png, plazasarg, pubwebfi, etc.).
- Google Fonts links presentes en el HTML servido; color `#AB0A0A` (maynas-red) presente en el CSS servido.
- En el bundle: link nuevo `8029515-compromiso-de-integridad-institucional-n-001-vigente` ✅ y el link caído (`DOCUMENTOS_VARIOS/COMPROMISO`) ya no existe ✅.
- Las 7 secciones ("Función de integridad", "El modelo en 4 ideas", "Difusiones y noticias", "Unidad Funcional de Integridad", "Normativas", "Programa de integridad", "COMPROMISO DE INTEGRIDAD") presentes en el bundle ✅.

## 6. Rollback

En `/home/ubuntu/backups_muniweb_20260907_1145/`:
- `integridad.jsx.bak` (versión Bulma anterior), `tailwind.config.js.bak`, `index.html.bak`.
- `dist_backup.tar.gz`: restaurar el dist anterior + rebuild (o directamente descomprimir sobre `dist/`) → recuperación < 2 min.

## 7. Pendientes / lecciones

- **Verificación visual pendiente del usuario en navegador** (Ctrl+Shift+R): carousel, filtros de la tabla, modal de noticias, link del COMPROMISO y offset del header (`pt-20 md:pt-36` vs altura del banner de logos del VPS).
- El VPS quedó con los cambios pendientes de otros módulos publicados al compilar (decisión aprobada).
- A futuro: al tumbar el proyecto viejo, la página ya está lista en el repo nuevo; este deploy solo elimina la deuda visual mientras tanto.
- El CSS viejo (`integridad.css`, `integridad-bulma.css`) quedó en el VPS sin usarse desde esta página (no se borró para no arriesgar; `bulma-scoped.css` lo usa `boletin.jsx`).

---

## 8. Addendum — 8 sep 2026: quitar imágenes del "sargento" del slider

**Pedido:** eliminar del slider de integridad `sargentolorespalza.jpg` y `plazasarg.png`, y borrar los archivos local y en el VPS. Cuidado: no dejar variables vacías/rotas en el slider.

### Cambios (idénticos en local y VPS)

| # | Acción | Detalle |
|---|---|---|
| 1 | Editar `integridad.jsx` | Quitar imports `maynas2` (sargentolorespalza.jpg) y `plaza` (plazasarg.png); `sliderImages` queda `[grafico, image]` (2 slides válidos, react-slick infinito OK) |
| 2 | Borrar archivos | `src/assets/img/sargentolorespalza.jpg` (156 KB) y `src/assets/img/plazasarg.png` (**16 MB**) en ambos entornos |
| 3 | Build | Local `pnpm run build` OK (4.16s) · VPS `npm run build` OK (10.15s, bundle `index-uIxcQeSC.js`, css `index-rOt_c819.css`) |

- Verificado antes de borrar (grep): ninguna otra referencia a esas imágenes ni en local ni en el src del VPS (el `maynas2` de `boletin.jsx` es otra imagen, `1.png`).
- Backup VPS: `integridad.jsx.bak-20260908` en `/home/ubuntu/backups_muniweb_20260907_1145/` (el `.bak` de ayer quedó intacto).
- Nota: `plazasarg.png` de 16 MB era el asset más pesado del build; su salida reduce el dist (Vite vacía `dist/` en cada build → los hashes viejos desaparecen solos).

### Verificación post-deploy

- `dist/assets/` sin archivos `*sarg*`; bundle sin referencias a `sargento`/`plazasarg`; referencias a `raficooo-C3oRKLuY.png` e `image-C-1g1lOn.png` presentes.
- curl: `/` → 200, `/integridad` → 200 (sirve `index-uIxcQeSC.js`), bundle/CSS → 200, imágenes del slider → 200.
- Pendiente: verificación visual en navegador (Ctrl+Shift+R) — slider ahora rota solo 2 imágenes.

