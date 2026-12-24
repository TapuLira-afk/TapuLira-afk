# Plan de implementación: README de perfil GitHub (TapuLira-afk)

**Fecha:** 2026-12-24 · **Spec:** `docs/superpowers/specs/2026-12-24-github-profile-readme-design.md` (aprobada)

## Contexto verificado (2026-12-24)

- Refs de acciones existentes: `Platane/snk@v3`, `crazy-max/ghaction-github-pages@v5`,
  `yoshi389111/github-profile-3d-contrib@latest` (también tag `v0.9.3`).
- La acción 3D **no commitea sola**: genera 10 SVG en la raíz del repo y el workflow
  hace commit+push. Archivos generados por defecto: `profile-green(-animate)`,
  `profile-season(-animate)`, `profile-south-season(-animate)`, `profile-night-view`,
  `profile-night-green`, `profile-night-rainbow`, `profile-gitblock`.
  Se usará **`profile-gitblock.svg`** (el icónico, fondo oscuro).
- Widgets con HTTP 200 verificado con el usuario `TapuLira-afk`: capsule-render,
  readme-typing-svg, github-readme-stats (api, top-langs, pin), streak-stats,
  github-profile-summary-cards (productive-time, theme=tokyo-night),
  gh-readme-activity-graph (react-dark), komarev, shields.io.
- Excluidos: trophies (402) y `github-readme-activity-graph.vercel.app` (402).
- `actionlint` v1.7.12 instalado en `~/.local/bin/actionlint`.

## Task 1: README.md

Crear `/home/lira/Documentos/GitHub/TapuLira-afk/README.md` (español), en este orden:

1. **Cabecera**: `capsule-render` (waving, gradient, height=120) + `<h1>` "Hola, soy Lira 👋"
   + `readme-typing-svg` con líneas: `Full-Stack Developer` / `React · Angular · Java · Spring Boot`
   / `Construyendo cosas que aprendo` (centrado, width=520, height=45).
2. **Sobre mí**: 4 bullets neutros — full-stack (React/Angular + Java/Spring Boot + Docker),
   proyectos reales (APIs, juegos, herramientas), Gaeñu, enlace al portfolio.
3. **Stack tecnológico**: 13 badges `for-the-badge` (Java, Spring Boot, Angular, React,
   TypeScript, JavaScript, Express, Docker, Kafka, PostgreSQL, MongoDB, Vite, Git).
4. **Estadísticas**: fila 1 = `github-readme-stats` (show_icons, hide_border, tokyonight)
   + `top-langs` compact; fila 2 = `streak-stats` (tokyonight) + `summary-cards`
   productive-time (tokyo-night, utcOffset=1).
5. **Proyectos destacados**: pin cards (theme=tokyonight, hide_border, width=400) en filas
   de 2, con descripción de una línea debajo de cada fila:
   - Porfolio + game_card
   - buscador-gasolineras + organizador-tareas-almacenamiento
   - guia-estilos-talento-dev (sola, centrada)
   - Bloque especial **Gaeñu**: `raw.githubusercontent.com/TapuLira-afk/gaenu-hispano/main/preview.png`
     (width=480) + descripción.
6. **Actividad**: 3D `./profile-gitblock.svg` (width=100%) → gráfico de actividad
   (`gh-readme-activity-graph`, react-dark, hide_border, area) → serpiente dark desde
   `raw.githubusercontent.com/TapuLira-afk/TapuLira-afk/output/github-contribution-grid-snake-dark.svg`.
7. **Pie**: contador komarev (for-the-badge).

Descripciones (verificadas en los repos):

- **Porfolio**: portfolio personal: aplicaciones con Angular/React y APIs en Java/Spring Boot
  + demo viva `https://tapulira-afk.github.io/Porfolio/`.
- **game_card**: juego de cartas por web: construye mazos de criaturas y combátelos contra el
  ordenador ronda a ronda.
- **buscador-gasolineras**: consulta gasolineras por municipio y compara precios usando la API
  oficial de carburantes.
- **organizador-tareas-almacenamiento**: tablero Kanban con arrastrar y soltar (SortableJS),
  contadores, barra de progreso y persistencia en localStorage.
- **guia-estilos-talento-dev**: referencia visual interactiva: fundamentos de diseño, paletas
  por perfil, tipografía, espaciado y componentes UI.
- **gaenu-hispano**: fuente de escritura a mano con las 16 marcas de acento del español
  (á é í ó ú ü ñ ¿ ¡), sintetizadas sobre los glifos de Gaegu; TTF y WOFF2 lista para web.

## Task 2: `.github/workflows/profile-update.yml`

Crear `/home/lira/Documentos/GitHub/TapuLira-afk/.github/workflows/profile-update.yml`:

- `name: Actualizar perfil`; disparadores: `schedule` cron `"30 3 * * *"` + `workflow_dispatch`;
  `permissions: contents: write`.
- Job `serpiente`: `Platane/snk@v3` (`github_user_name: ${{ github.repository_owner }}`,
  outputs light + `?palette=github-dark` en `dist/`) → `crazy-max/ghaction-github-pages@v5`
  (`target_branch: output`, `build_dir: dist`, `keep_history: false`).
- Job `contribuciones-3d`: `actions/checkout@v4` → `yoshi389111/github-profile-3d-contrib@latest`
  (env `GITHUB_TOKEN` + `USERNAME: ${{ github.repository_owner }}`) → commit
  `"chore: actualizar contribuciones 3D"` y push solo si hay cambios.

## Task 3: Verificación

1. `~/.local/bin/actionlint` sobre el workflow → exit 0.
2. `python3` + `yaml.safe_load` sobre el workflow → sin excepciones.
3. Extraer todas las URLs `https://` del README y hacer `curl` a cada una → esperar 200,
   excepto la URL de la serpiente en la rama `output` (404 esperado hasta la primera ejecución).
4. Comprobar que las rutas relativas (`./profile-gitblock.svg`) están bien formadas.

## Task 4: Commit local (el usuario sube el repo)

- `git init -b main` en `/home/lira/Documentos/GitHub/TapuLira-afk` si no existe `.git`.
- Config de usuario local si falta la global (TapuLira-afk / tapulira21@gmail.com).
- `git add README.md .github` + commit: `feat: README de perfil con widgets dinámicos y workflow de actualización`.
- `docs/` queda **sin trackear** (diseño + plan): el usuario decide si lo incluye o lo borra.
- **Sin remote ni push**: el usuario crea el repo en GitHub y lo sube (instrucciones en el mensaje final).