# Diseño: escenas animadas OMORI en el README del perfil

**Fecha:** 2026-12-24 · **Estado:** aprobada · **Autor:** Lira + OpenCode

## Intención

Añadir al README del perfil dos escenas pixel-art animadas (fan-art estilo OMORI):
una al inicio con el grupo caminando hacia la derecha de día, y una al final
caminando hacia la izquierda de noche. Incluir un sprite self-insert de Lira
basado en su avatar de GitHub.

## Decisiones confirmadas (conversación 2026-12-24)

- La escena de día **sustituye** al banner de capsule-render.
- Sprite self-insert: **gorra hacia atrás**, **al frente de la fila**.
- Estilo: pixel-art OMORI tal cual las fotos de referencia — píxeles gruesos,
  contorno negro, paleta limitada de alto contraste. La escena de noche lleva
  **extra cuidado** (más detalle y ambiente).
- Grupo que camina: Lira al frente; detrás Kel, Hero, Aubrey, Omori y Basil.

## Escenas

### Día — `assets/omori-dia.svg` (~960×240)

- Cielo verde pastel (referencia), sol, nubes a la deriva.
- Suelo rosa/tierra con franjas que se desplazan hacia la izquierda (ilusión de
  avance hacia la derecha).
- Personajes caminando in situ con ciclo de piernas + rebote suave; loop ~14 s.

### Noche — `assets/omori-noche.svg` (~960×240)

- Cielo morado/índigo, luna, estrellas que titilan, hierba en silueta.
- Easter egg: el gato que gotea de la referencia.
- Mismo grupo caminando hacia la izquierda; el suelo se desplaza hacia la
  derecha; loop ~14 s. Escena más detallada (fondo con capas, estrellas, goteo).

## Sprite de Lira (self-insert)

Del avatar (boceto monocromo): bowl cut negro, gorra oscura **hacia atrás**, ojos
quietos entrecerrados, boquita pequeña, **camisa de cuadros blanco/negro**, piel
clara, pants oscuros, zapatos blancos. Proporciones según referencia OMORI:
cabeza grande (~½ de la altura), extremidades cortas, contorno negro.

## Restricciones técnicas (verificadas)

- GitHub sanitiza el README: nada de `<svg>` inline, `<script>`, `<style>` ni
  `style=` dentro del markdown.
- SVGs animados como archivos del repo + `![]()` con ruta relativa funcionan
  (mismo mecanismo del typing SVG y la serpiente).
- Animación por **SMIL** (`<animate>`, `<animateTransform>`, `<set>`); sin CSS
  `@keyframes` (fuentes contradictorias) ni JS.
- Píxel: `shape-rendering="crispEdges"`, 1 unidad SVG = 1 píxel, escalas enteras.
- Sin GitHub Actions nuevo: los assets son estáticos y se commitean al repo.

## Cambios en el README

1. Reemplazar el `<img>` de capsule-render por `./assets/omori-dia.svg`
   (width 100%).
2. Insertar `./assets/omori-noche.svg` entre el calendario 3D y el pie (antes de
   la línea `---`).

## No-objetivos

- Sprites exactos del juego (IP de OMOCAT): fan-art pixel original hecho a mano.
- Push: lo hace el usuario (commit local preparado; regla vigente).
- Cambios al workflow existente (calendario 3D) o al resto del README.

## Verificación

- Fotogramas locales: chromium con `--virtual-time-budget` en varios ms para
  confirmar que la animación cambia con el tiempo (día y noche).
- Página completa: receta Playwright (`/tmp/opencode/shot2.js` + chromium del
  sistema) → captura; revisión visual/OCR con Vi3ion.
- SVGs bien formados (python `xml.etree` o `xmllint`).

## Tamaño y plan

Pequeño-medio. Tras la aprobación: plan de implementación (writing-plans) →
SVGs + README + verificación.