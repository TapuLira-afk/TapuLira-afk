# Diseño: README de perfil GitHub — TapuLira-afk

**Fecha:** 2026-12-24 · **Estado:** aprobada e implementada · **Autor:** Lira + OpenCode

## Intención

Repositorio público `TapuLira-afk/TapuLira-afk` cuyo `README.md` se renderiza en el
perfil de GitHub: mostrar el trabajo de Lira (full-stack: React/Angular + Java/Spring),
estadísticas y contribuciones animadas. Audiencia: reclutadores y programas
(Talento.Dev). README en español.

## Objetivos

- README de perfil con cabecera, sobre mí, stack, stats, tarjetas de proyectos y
  contribuciones animadas (serpiente, 3D, gráfico de actividad).
- Automatización diaria vía GitHub Actions (serpiente y contribuciones 3D).
- Todo verificado antes del push: URLs de widgets con 200, sintaxis YAML válida.

## No-objetos

- Spotify / WakaTime (requieren cuentas o despliegues externos).
- `tdsgt` (no es público; decisión del usuario: ignorarlo).
- `lowlighter/metrics` (descartado: pesado y complejo de mantener).
- Trofeos en la v1: la instancia pública devuelve HTTP 402 (ver Restricciones).

## Restricciones

- No hay `gh` CLI ni token en el entorno → el usuario crea el repo desde el navegador
  (público, vacío).
- `github-profile-trophy` (instancia pública de ryo-ma): HTTP 402 persistente →
  excluido de la v1. Si se quiere, se auto-aloja en Vercel en el futuro.
- `github-readme-activity-graph.vercel.app`: HTTP 402 → se usa la instancia mantenida
  `gh-readme-activity-graph.vercel.app` (verificado 200).
- Las instancias públicas de stats pueden fallar esporádicamente: aceptable, sin SLA.

## Enfoques (decidido en conversación)

- **B) Dinámico con animaciones — ELEGIDO**: stats + tarjetas + serpiente + 3D +
  actividad, con workflow diario.
- A) Limpio/ligero (sin Actions): descartado, menos impacto visual.
- C) lowlighter/metrics: descartado, pesado y complejo.

## Composición (de arriba a abajo)

1. **Cabecera**: divisor `capsule-render` (waving) + `readme-typing-svg` con líneas:
   "Full-Stack Developer", "React · Angular · Java · Spring Boot",
   "Construyendo cosas que aprendo".
2. **Sobre mí**: 3-4 bullets — qué hago, qué estoy aprendiendo, enlace al portfolio.
3. **Stack tecnológico**: badges shields (Java, Spring Boot, Angular, React,
   TypeScript, JavaScript, Express, Docker, Kafka, PostgreSQL, MongoDB, Vite, Git).
4. **Stats**: `github-readme-stats` (show_icons, hide_border) + `top-langs` compact +
   `streak-stats`. Opcional: `github-profile-summary-cards` productive-time.
5. **Proyectos destacados** (tarjetas `pin` de github-readme-stats + descripción):
   - **Porfolio** (enlace a la demo viva: tapulira-afk.github.io/Porfolio/)
   - **gaenu-hispano** (tarjeta especial con `preview.png`: fuente manuscrita con
     acentos españoles — proyecto visualmente distintivo)
   - **game_card** (juego de cartas web)
   - **buscador-gasolineras** (API oficial de precios de carburantes)
   - **organizador-tareas-almacenamiento** (Kanban con drag & drop)
   - **guia-estilos-talento-dev** (guía de estilo de Talento.Dev)
6. **Actividad**: gráfico de actividad (URL gh-readme-activity-graph) + contribuciones
   3D (acción 3d-contrib) + serpiente (acción snk, variante dark).
7. **Pie**: contador de visitas (komarev) + enlace al portfolio.

## Automatización (un único workflow `.github/workflows/profile-update.yml`)

- Disparadores: `schedule` (cron diario) + `workflow_dispatch`.
- Job `snake`: `Platane/snk@v3` → `dist/github-contribution-grid-snake-dark.svg`
  (+ variante light) → publica en la rama `output`.
- Job `contribuciones-3d`: `yoshi389111/github-profile-3d-contrib@latest` con
  `GITHUB_TOKEN` + `USERNAME` → la acción genera los SVG **en la raíz del repo**
  (no commitea sola); el workflow hace commit + push si hay cambios.
- El README referencia `raw.githubusercontent.com/.../output/...` (serpiente) y
  `./profile-gitblock.svg` (3D, el icónico de fondo oscuro).

## Decisiones tomadas (corregibles)

- README en español; widgets con tema oscuro consistente con la serpiente/3D.
- Proyectos destacados: los 6 listados. `armeria`, `Login`, `Registro_Enunciado` y
  `El-Reloj-del-Juicio-Final` son ejercicios; `Project-2026` es un meta-repo de
  aprendizaje → se excluyen de las tarjetas.
- `gaenu-hispano` lleva tarjeta especial con imagen de preview.
- Trofeos excluidos (402). Sin WakaTime ni Spotify.
- Pasos manuales del usuario: crear el repo (público, vacío), fijar 6 repos en la
  pestaña "Pinned" del perfil, y opcionalmente la bio sugerida:
  "Full-Stack Developer · React + Angular + Java · Portfolio: tapulira-afk.github.io/Porfolio"

## Qué queda para quien implemente

- Verificar en build todas las URLs (capsule-render incluido) y ajustar tema/parámetros.
- Commits convencionales en español; verificación = curl a todas las URLs + validación
  YAML del workflow (actionlint si está disponible).
- El usuario crea el repo remoto; se añade como `origin` y se hace push.

## Tamaño y plan

Pequeño-medio. Tras la aprobación: plan de implementación (writing-plans) → README +
workflow + verificación + push + verificación del rendering.

## Notas de implementación (2026-12-24)

- Implementado en `README.md` + `.github/workflows/profile-update.yml`; validado con
  actionlint v1.7.12, YAML y las 37 URLs del README (todas 200; la serpiente en la
  rama `output` da 404 hasta la primera ejecución del workflow).
- Correcciones sobre este diseño: Tailwind → Express (stack real del portfolio);
  el 3D vive en la raíz del repo (`profile-gitblock.svg`), no en `profile-3d-contrib/`;
  la acción 3D no commitea — lo hace el workflow.
- El usuario sube el repo él mismo (commit local `a35a1ad` preparado; `docs/` sin
  trackear). Pendiente tras el push: ejecutar el workflow una vez (Actions → Run
  workflow) para generar serpiente y 3D.