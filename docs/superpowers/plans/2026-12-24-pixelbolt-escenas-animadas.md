# Plan: escenas animadas OMORI con Pixelbolt (APNG)

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Añadir al README del perfil dos escenas pixel-art animadas estilo OMORI (fan-art) en formato **APNG**: una de día al inicio (sustituye el banner de capsule-render) y una de noche entre el calendario 3D y el pie. Un grupo de 6 personajes camina in situ (Lira al frente); el suelo, las nubes y las estrellas se animan para dar vida y la ilusión de avance.

**Architecture:** Pipeline Pixelbolt (todo JSON, sin SVG manual):
1. **Personajes**: recetas `pixelforge-poses` → `pixelbolt compile` → `.recipe.json`.
2. **Decoración** (cielos, suelos, nubes, gato): recetas manuales v1 usadas **directamente** como assets de escena (sin compilar).
3. **Escena**: JSON `pixelforge-scene` → `pixelbolt compile` (hornea las animaciones) → `.recipe.json`.
4. **Render**: `pixelbolt render <recipe> --scale 5` → APNG en `build/<nombre>/animations/play.png` → se copia a `assets/omori-dia.png` / `assets/omori-noche.png`.

Fuentes versionadas en el repo bajo `assets/omori/`; intermedios en `build/` (gitignored). Verificación: PIL (tamaño/frames/loop) + Vi3ion (revisión visual).

**Tech Stack:** Pixelbolt v0.26.0 (npm global), Python 3 + PIL, Vi3ion.

**Spec:** `docs/superpowers/specs/2026-12-24-omori-escenas-animadas-design.md` — el contenido de diseño sigue vigente.

> Este plan **reemplaza** a la versión SVG/SMIL anterior (rechazada por el usuario: «es horrible»). La sección «Restricciones técnicas» del spec (SVG/SMIL) queda obsoleta por el cambio de motor; escenas, personajes, estilo y ubicación en el README siguen en vigor.

## Desviaciones respecto al spec (decisiones posteriores del usuario)

- Motor: **Pixelbolt** en vez de SVG manual; formato **APNG** (extensión `.png`).
- Loop: **14080 ms exactos** (≈14 s del spec) con loop perfecto.
- Rutas finales: `assets/omori-dia.png` y `assets/omori-noche.png` (no `.svg`).

## Reglas globales (permanentes)

- **NO hacer push.** Solo commits locales; el usuario pushea manualmente.
- README en **español**. **Nunca mencionar `tdsgt`** (repo privado).
- **Fan-art pixel original**: no sprites exactos del juego (IP de OMOCAT).
- El usuario es **director de arte**: dos pausas de revisión visual (Task 2: Lira/estilo; Task 7: escenas finales). No continuar sin aprobación.
- Commits convencionales en español, uno por tarea.
- Sin GitHub Actions nuevos; sin tocar el workflow del calendario 3D ni el resto del README.

## Contexto verificado (no redescubrir)

Pipeline probado end-to-end el 2026-12-24 en `/tmp/opencode/pb-test/`:

```bash
# personaje: poses -> recipe
pixelbolt compile assets/omori/characters/lira.poses.json --out build/lira.recipe.json --force
# decoración: recetas manuales v1 -> se usan directo como asset de escena (sin compilar)
# escena: scene -> recipe horneada
pixelbolt compile assets/omori/scenes/dia.scene.json --out build/dia.recipe.json --force
# render: recipe -> APNG
pixelbolt render build/dia.recipe.json --scale 5 --out build/dia
# -> build/dia/animations/play.png  (APNG, RGBA, loop infinito)
```

Hechos confirmados empíricamente:

- **Quantum de muestreo**: el APNG se muestrea a la duración del frame **mínimo** de la escena. Con todos los frames a 160 ms → 160 ms/frame.
- **Ciclo de caminata**: 8 poses × `duration` por pose. `duration: 160` → ciclo de 1280 ms (8×160).
- **Caminar a la izquierda**: template `walk` con `speed` negativo genera poses espejadas (`walk-left-*`).
- **`phase`** por instance (ms, 0–60000) desincroniza ciclos.
- **Assets reutilizables**: varias instances pueden compartir un mismo asset (probado).
- **Restricciones de horneado**: las instances son placements fijos (nada de `repeat`/`trajectory`/`step`); `scene.lighting` no se puede preservar.
- `pixelbolt compile` **falla si el output ya existe** → siempre `--force`.
- `anchor` de instance: `[x,y]` (offset en píxeles del asset, top-left) o `"frame"` (anchor por frame del atlas; en la prueba funcionó con los pies en la línea de suelo).
- **Tamaño**: ~4.4 KB/frame a 480×240 → a 960×240 (~2× área) ~9–12 KB/frame; 88 frames ≈ **0.8–1.1 MB** por escena. Aceptable para README.
- GitHub sanitiza el README: nada de `<svg>` inline; el **APNG funciona con `<img>`/`![]()` y ruta relativa** (mismo mecanismo del typing SVG y la serpiente).
- `pixelbolt render` rechaza archivos de escena («this is a scene, not a recipe») → las escenas pasan por `compile` primero.

## Constantes de diseño

| Constante | Valor | Motivo |
|---|---|---|
| Lienzo base | **192×48** | escala 5 → 960×240 (el spec pide ~960×240) |
| Escala de render | **5** | 960×240, píxel grueso visible |
| Duración de escena | **14080 ms** | = 88 frames × 160 ms; ≈14 s del spec |
| Quantum | **160 ms** | todos los frames de todas las recetas a 160 ms |
| Caminata | `duration: 160`, 8 poses | ciclo 1280 ms → 11 ciclos en la escena |
| Scroll de suelo | 8 frames × 160 ms, 2 px/frame | período de patrón 16 px → wrap perfecto |
| Nubes | 8 frames × 160 ms, 8 px/frame | 3 nubes cada 64 px en lienzo de 192 → wrap perfecto |
| Estrellas titilantes | 11 frames × 160 ms | período 1760 ms → 8 en la escena |
| Goteo del gato | 8 frames × 160 ms | período 1280 ms → 11 en la escena |

- **Longitudes de ciclo válidas**: `k` frames de 160 ms donde `k` divide a 88 → {1, 2, 4, 8, 11, 22, 44, 88}. Cualquier otro período rompe el loop perfecto.
- **Línea de suelo**: franja de suelo en y=38..48 (10 px); pies de los personajes en **y=39** (1 px de solape).
- **Personajes**: ~32 px de alto (cabeza ~16 px ≈ mitad, proporciones OMORI), ~22 px de ancho, contorno negro, paleta limitada.
- **Fila de día** (camina a la derecha → el frente va a la derecha): Lira x=152, Kel 126, Hero 100, Aubrey 74, Omori 48, Basil 24.
- **Fila de noche** (camina a la izquierda → el frente va a la izquierda): Lira x=10, Kel 36, Hero 62, Aubrey 88, Omori 114, Basil 140; gato en [166, 12].
- **Fases** (desincronizar ciclos): Lira 0, Kel 160, Hero 320, Aubrey 480, Omori 640, Basil 800.
- **Orden de instances = orden de dibujo**: Lira siempre la **última** instance (queda al frente).
- **Paleta día**: cielo `#B8E8C0` (verde pastel), suelo rosa/tierra `#E9A8C9` con franjas `#D887B2`, sol `#FFE9A0`, nubes `#F8FBF5`.
- **Paleta noche**: cielo bandas índigo→morado `#241543`/`#3A2A68`, suelo `#17102E`, hierba `#1E1638`, luna `#F5EFC9`, estrellas `#FFF7C0`, gato `#0E0A1E`, goteo `#7FD8FF`.

---

### Task 1: Scaffolding

**Files:**
- Create: directorios `assets/omori/characters/`, `assets/omori/scenery/`, `assets/omori/scenes/`, `build/`
- Modify: `.gitignore` (añadir `build/`; si no existe, crearlo con solo esa línea)

- [ ] **Step 1: crear directorios**

```bash
cd /home/lira/Documentos/GitHub/TapuLira-afk
mkdir -p assets/omori/characters assets/omori/scenery assets/omori/scenes build
```

- [ ] **Step 2: gitignore para intermedios**

```bash
grep -qx 'build/' .gitignore 2>/dev/null || echo 'build/' >> .gitignore
```

- [ ] **Step 3: commit**

```bash
git add -A
git commit -m "chore: estructura de fuentes para las escenas OMORI (Pixelbolt)"
```

---

### Task 2: Lira — ancla de estilo (PAUSA DE REVISIÓN #1)

**Files:**
- Create: `assets/omori/characters/lira.poses.json`

**Referencias de estructura** (copiar forma, adaptar contenido): `/tmp/opencode/pb-test/hero.poses.json` y `$(npm root -g)/pixelbolt/examples/four-way-knight.poses.json`. Campos: `format` (`pixelforge-poses`), `version`, `name`, `width`, `height`, `palette`, `ramps`, `light`, `parts` (bone/mass/rows con anchor/views), `poses` (attach/angle/at), `rig` (body/head/ground/rest/legs/arms), `motions` (templates), `sheet.columns`.

**Spec de Lira** (autoritativo — del usuario y su avatar):

- Lienzo **24×32** px; cabeza ~16 px (½ de la altura), extremidades cortas, contorno negro `#141414`.
- **Bowl cut negro** `#141414` con patillas hasta la mandíbula.
- **Gorra oscura hacia atrás**: corona `#2B2B2B` con banda frontal `#5A5A5A`; **sin ala sobre la cara**.
- Ojos quietos entrecerrados `#141414` (2×1 cada uno); boquita pequeña `#8A6A52`; piel clara `#F4E7CE`.
- **Camisa de cuadros blanco/negro**: bloques 2×2 alternando `#EFEFEF`/`#1F1F1F`.
- Pants oscuros `#3A3A3A`; zapatos blancos `#EFEFEF`.
- Parts: `head` (pelo + gorra + cara), `body` (camisa de cuadros), `arm-l`, `arm-r`, `leg-l`, `leg-r`.
- `rig`: piernas caminan, brazos oscilan (patrón del ejemplo de referencia).
- `motions`: `walk` = `{ "duration": 160, "speed": 24 }`; `walk-left` = `{ "duration": 160, "speed": -24 }` (poses espejadas).
- `sheet.columns`: 8.

**Contingencia:** si dos templates `walk` en la misma receta fallan al compilar, duplicar el archivo por dirección (`lira.poses.json` derecha + `lira-izq.poses.json` izquierda, cambiando solo el signo de `speed`) y aplicar lo mismo al elenco.

- [ ] **Step 1: escribir la receta** (estructura de la referencia; pixel art Following las imágenes `/tmp/opencode/refs/ref-{1,2,3}.*`: píxeles gruesos, contorno negro, paleta limitada).
- [ ] **Step 2: compilar**

```bash
pixelbolt compile assets/omori/characters/lira.poses.json --out build/lira.recipe.json --force
```

Expected: `ok: true`, 8 poses de `walk` y `walk-left`.

- [ ] **Step 3: hoja de sprites**

```bash
pixelbolt render build/lira.recipe.json --scale 8 --out build/lira-sheet
```

Expected: `build/lira-sheet/` con la sheet y `animations/walk*`.

- [ ] **Step 4: revisar con Vi3ion** los frames de `walk`: personaje reconocible, sin extremidades sueltas ni artefactos, contorno continuo, gorra hacia atrás visible.
- [ ] **Step 5: PAUSA — mostrar a Lira el resultado y esperar aprobación.** Iterar (Step 1–4) hasta que apruebe. No continuar sin su OK.
- [ ] **Step 6: commit**

```bash
git add assets/omori/characters/lira.poses.json
git commit -m "feat: receta pixel-art de Lira (self-insert estilo OMORI)"
```

---

### Task 3: Elenco (5 recetas)

**Files:**
- Create: `assets/omori/characters/{kel,hero,aubrey,omori,basil}.poses.json`

Misma estructura y mismos `motions` (`walk`/`walk-left`, `duration: 160`) que Lira; lienzo 24×32; contorno `#141414`. Looks canon como base (fan-art); **propuesta inicial** de paletas — el ajuste fino va contra las imágenes de referencia y la revisión del usuario:

| Personaje | Pelo/cabeza | Piel | Parte superior | Parte inferior | Zapatos |
|---|---|---|---|---|---|
| **Omori** | pelo negro corto `#141414` | `#F7F3EA` | camiseta `#EFEFEF` | shorts `#1F1F1F` | `#EFEFEF` |
| **Kel** | gorra roja hacia atrás `#D9534F`, pelo `#8A5A3A` | `#F2D3B0` | camiseta `#EFEFEF` con franja roja | shorts `#4A6FA5` | `#EFEFEF` |
| **Hero** | pelo castaño claro `#D9B36A` (el más alto del grupo, ~34 px) | `#F2D3B0` | jersey `#E4C55A` | pants `#4A4A6A` | `#EFEFEF` |
| **Aubrey** | pelo largo rubio `#E8C87A` | `#F2D3B0` | top `#2A2A2A` | falda `#3A3A3A` | `#EFEFEF` |
| **Basil** | pelo claro `#C9B08A` | `#F7E8D8` | camiseta `#EFEFEF` | shorts verdes `#7A9A6A` | `#EFEFEF` |

- [ ] **Step 1: escribir las 5 recetas** (variando parts/paletas; misma base que Lira).
- [ ] **Step 2: compilar cada una**

```bash
for c in kel hero aubrey omori basil; do
  pixelbolt compile assets/omori/characters/$c.poses.json --out build/$c.recipe.json --force
done
```

Expected: `ok: true` en las 5.

- [ ] **Step 3: hoja de contacto + Vi3ion**: renderizar cada receta a `--scale 8` y revisar las 6 hojas: siluetas distinguibles entre sí, sin artefactos, proporciones OMORI consistentes.
- [ ] **Step 4: commit**

```bash
git add assets/omori/characters/
git commit -m "feat: recetas pixel-art del elenco (Kel, Hero, Aubrey, Omori, Basil)"
```

---

### Task 4: Decoración de día

**Files:**
- Create: `assets/omori/scenery/sun-day.json`, `assets/omori/scenery/cloud-day.json`, `assets/omori/scenery/ground-day.json`

Formato de receta manual v1 (ver `/tmp/opencode/pb-test/ground-scroll.json` como plantilla): `version`, `name`, `width`, `height`, `palette`, `symbols` (nombre→rows), `frames` (name, duration, ops: `stamp`/`ellipse`/`line`), `animations` (nombre→lista de frames). **Todos los frames a `duration: 160`.**

- **`sun-day.json`**: lienzo 20×20; disco solar `#FFE9A0` (ellipse/rows) con rayos opcionales del mismo color; **estático** (1 frame, sin animation).
- **`cloud-day.json`**: lienzo **192×20**; 3 nubes `#F8FBF5` (~24×10, rects apilados tipo bloque) en x=10, 74, 138 (período 64 px). Animation `drift`: **8 frames × 160 ms**, cada frame desplaza las nubes **8 px a la izquierda** con wrap en 192 (estampar cada nube también en x±192 cuando cruce el borde; tras 8 frames el desplazamiento total es 64 px = período → loop perfecto).
- **`ground-day.json`**: lienzo **192×10**; suelo rosa/tierra `#E9A8C9` con borde superior oscuro y franjas `#D887B2` (patrón con período 16 px, estampado con copia desplazada +192 para el wrap). Animation `scroll`: **8 frames × 160 ms**, desplazamiento **2 px/frame hacia la IZQUIERDA** (el mundo se mueve a la izquierda mientras el grupo camina a la derecha; 8×2=16 px = período → wrap perfecto).

- [ ] **Step 1: escribir las 3 recetas** siguiendo la plantilla `ground-scroll.json` (su patrón de wrap con 4 copias estampadas es la referencia para el seam invisible).
- [ ] **Step 2: verificar cada una** (probar render directo de la receta manual):

```bash
for r in sun-day cloud-day ground-day; do
  pixelbolt render assets/omori/scenery/$r.json --scale 2 --out build/check-$r || echo "FALLO $r"
done
```

Expected: sin `FALLO`. Si `render` no acepta recetas manuales sueltas, la verificación queda para la escena (Task 6) — no bloqueante.

- [ ] **Step 3: Vi3ion** en los frames de `cloud-day` y `ground-day`: el wrap no muestra costuras; las nubes/franjas se desplazan.
- [ ] **Step 4: commit**

```bash
git add assets/omori/scenery/
git commit -m "feat: decoración de día — sol, nubes a la deriva y suelo desplazable"
```

---

### Task 5: Decoración de noche (más detalle y ambiente)

**Files:**
- Create: `assets/omori/scenery/sky-night.json`, `assets/omori/scenery/ground-night.json`, `assets/omori/scenery/cat-night.json`

- **`sky-night.json`**: lienzo **192×38** (toda el área del cielo): bandas horizontales índigo→morado (`#241543` arriba → `#3A2A68` abajo), **luna** `#F5EFC9` (~16×16, círculo con 2–3 puntos de cráteres) en la zona superior, **12 estrellas** `#FFF7C0` (1–2 px) repartidas. Animation `twinkle`: **11 frames × 160 ms** — cada frame dibuja un subconjunto rotatorio de las estrellas (algunas encendidas, otras apagadas) → período 1760 ms. Luna y bandas estáticas en todos los frames.
- **`ground-night.json`**: lienzo **192×10**; suelo oscuro `#17102E` con **hierba en silueta** `#1E1638` en el borde superior (matas pequeñas, patrón con período 16 px, wrap con copia +192). Animation `scroll`: **8 frames × 160 ms**, **2 px/frame hacia la DERECHA** (el grupo camina a la izquierda), wrap perfecto.
- **`cat-night.json`**: lienzo **24×28**; **gato negro sentado** `#0E0A1E` (silueta: orejas, cuerpo, cola) sobre una caja/techo oscuro `#241543` con borde visible; **gota** `#7FD8FF` (2×3) que cae desde el gato (boca o borde de la caja). Animation `drip`: **8 frames × 160 ms**, la gota cae ~10 px y se repone (período 1280 ms). Easter egg del spec («el gato que gotea de la referencia»).

- [ ] **Step 1: escribir las 3 recetas**.
- [ ] **Step 2: verificar** con el mismo bucle de `render` de la Task 4 (no bloqueante si no acepta recetas sueltas).
- [ ] **Step 3: Vi3ion** en los frames: titileo de estrellas perceptible entre frames, goteo visible, wrap sin costuras.
- [ ] **Step 4: commit**

```bash
git add assets/omori/scenery/
git commit -m "feat: decoración de noche — cielo con estrellas, suelo y gato goteando"
```

---

### Task 6: Escena de día

**Files:**
- Create: `assets/omori/scenes/dia.scene.json`
- Produce: `assets/omori-dia.png`

Formato `pixelforge-scene` (ver `/tmp/opencode/pb-test/test.scene.json`): `format`, `version`, `name`, `width`, `height`, `background`, `duration`, `assets` (nombre→archivo), `instances` (name, asset, at, anchor, animation, phase). Esqueleto:

```json
{
  "format": "pixelforge-scene",
  "version": 1,
  "name": "omori-dia",
  "width": 192,
  "height": 48,
  "background": "#B8E8C0",
  "duration": 14080,
  "assets": {
    "lira": "build/lira.recipe.json",
    "kel": "build/kel.recipe.json",
    "hero": "build/hero.recipe.json",
    "aubrey": "build/aubrey.recipe.json",
    "omori": "build/omori.recipe.json",
    "basil": "build/basil.recipe.json",
    "sun": "assets/omori/scenery/sun-day.json",
    "clouds": "assets/omori/scenery/cloud-day.json",
    "ground": "assets/omori/scenery/ground-day.json"
  },
  "instances": [
    { "name": "sun",    "asset": "sun",    "at": [166, 6] },
    { "name": "clouds", "asset": "clouds", "at": [0, 8], "animation": "drift", "phase": 0 },
    { "name": "ground", "asset": "ground", "at": [0, 38], "animation": "scroll", "phase": 0 },
    { "name": "basil",  "asset": "basil",  "at": [24, 39],  "anchor": "frame", "animation": "walk", "phase": 800 },
    { "name": "omori",  "asset": "omori",  "at": [48, 39],  "anchor": "frame", "animation": "walk", "phase": 640 },
    { "name": "aubrey", "asset": "aubrey", "at": [74, 39],  "anchor": "frame", "animation": "walk", "phase": 480 },
    { "name": "hero",   "asset": "hero",   "at": [100, 39], "anchor": "frame", "animation": "walk", "phase": 320 },
    { "name": "kel",    "asset": "kel",    "at": [126, 39], "anchor": "frame", "animation": "walk", "phase": 160 },
    { "name": "lira",   "asset": "lira",   "at": [152, 39], "anchor": "frame", "animation": "walk", "phase": 0 }
  ]
}
```

(Orden de instances = orden de dibujo: Lira al final, al frente. Si las rutas de `assets` no resuelven, probar rutas relativas al archivo de escena.)

- [ ] **Step 1: escribir `dia.scene.json`** (desde el repo root).
- [ ] **Step 2: hornear**

```bash
pixelbolt compile assets/omori/scenes/dia.scene.json --out build/dia.recipe.json --force
```

Expected: `ok: true`, sin warnings sobre instances.

- [ ] **Step 3: renderizar**

```bash
pixelbolt render build/dia.recipe.json --scale 5 --out build/dia
```

Expected: `build/dia/animations/play.png` (APNG 960×240).

- [ ] **Step 4: verificar**

```bash
python3 - <<'EOF'
from PIL import Image
import os
p = 'build/dia/animations/play.png'
im = Image.open(p)
print('size:', im.size, '| frames:', im.n_frames, '| loop:', im.info.get('loop'), '| KB:', os.path.getsize(p)//1024)
EOF
```

Expected: `size: (960, 240)`, `frames: 88`, `loop` presente (0 o None según convención APNG), tamaño < 2048 KB. Luego Vi3ion en los frames 0 y 44: 6 personajes sobre el suelo, Lira al frente (derecha), sol y nubes visibles, sin artefactos.

- [ ] **Step 5: publicar el asset**

```bash
cp build/dia/animations/play.png assets/omori-dia.png
git add assets/omori/scenes/dia.scene.json assets/omori-dia.png
git commit -m "feat: escena de día OMORI (APNG) con el grupo caminando"
```

---

### Task 7: Escena de noche (PAUSA DE REVISIÓN #2)

**Files:**
- Create: `assets/omori/scenes/noche.scene.json`
- Produce: `assets/omori-noche.png`

Mismo formato que la escena de día, con estos cambios:

- `name`: `omori-noche`; `background`: `#241543`; assets: los 6 personajes (`walk-left`), `sky` → `sky-night.json` (animation `twinkle`), `ground` → `ground-night.json` (animation `scroll`), `cat` → `cat-night.json` (animation `drip`).
- Instances: cielo en `[0, 0]`; suelo en `[0, 38]`; gato en `[166, 12]`; fila invertida (frente a la izquierda): Lira x=10, Kel 36, Hero 62, Aubrey 88, Omori 114, Basil 140 — todas con `anchor: "frame"`, `animation: "walk-left"` y las mismas fases que el día.
- Orden de instances: … Basil, Omori, Aubrey, Hero, Kel, **Lira última** (al frente).

- [ ] **Step 1: escribir `noche.scene.json`**.
- [ ] **Step 2: hornear** `pixelbolt compile assets/omori/scenes/noche.scene.json --out build/noche.recipe.json --force` → `ok: true`.
- [ ] **Step 3: renderizar** `pixelbolt render build/noche.recipe.json --scale 5 --out build/noche` → `build/noche/animations/play.png`.
- [ ] **Step 4: verificar** (mismo script PIL de la Task 6 sobre `build/noche/animations/play.png`: 960×240, 88 frames, loop, < 2048 KB) + Vi3ion en frames 0/44: estrellas y luna visibles, gato con goteo, suelo desplazándose, Lira al frente (izquierda), escena más detallada que la de día.
- [ ] **Step 5: PAUSA — mostrar a Lira las DOS escenas** (`assets/omori-dia.png` y `assets/omori-noche.png` vía Vi3ion + ruta de archivo). Esperar aprobación. Iterar sobre recetas/escenas hasta que apruebe.
- [ ] **Step 6: publicar y commitear**

```bash
cp build/noche/animations/play.png assets/omori-noche.png
git add assets/omori/scenes/noche.scene.json assets/omori-noche.png
git commit -m "feat: escena de noche OMORI (APNG) — estrellas, luna y gato goteando"
```

---

### Task 8: Integración en el README

**Files:**
- Modify: `README.md`

- [ ] **Step 1: sustituir el banner** — reemplazar el bloque actual (líneas 1–3):

```html
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=120&section=header" width="100%" alt=""/>
</div>
```

por:

```html
<div align="center">
  <img src="./assets/omori-dia.png" width="100%" alt="Pixel art estilo OMORI: el grupo caminando hacia la derecha de día, con Lira al frente"/>
</div>
```

- [ ] **Step 2: insertar la escena de noche** justo después de la línea del calendario 3D (`./profile-3d-contrib/profile-gitblock.svg`) y **antes** de la línea `---` que precede al contador de visitas:

```html
<div align="center">
  <img src="./assets/omori-noche.png" width="100%" alt="Pixel art estilo OMORI: el grupo caminando hacia la izquierda bajo una noche morada, con luna, estrellas titilantes y un gato goteando"/>
</div>
```

- [ ] **Step 3: no tocar el resto del README** (ni el workflow del calendario 3D).
- [ ] **Step 4: commit**

```bash
git add README.md
git commit -m "feat: escenas OMORI en el README — día al inicio, noche al final"
```

---

### Task 9: Verificación final + traspaso

- [ ] **Step 1: preview local de página completa** — generar `preview.html` en la **raíz del repo** (convertir `![alt](ruta)` → `<img src="ruta" alt="alt">` antes del parser, porque el markdown no parsea dentro de `<div>`; renderizar con `markdown` + github-markdown-css de CDN), captura con chromium (`/usr/bin/chromium`, `--no-sandbox`) a `/tmp/opencode/profile-omori.png`, y comprobar 0 imágenes rotas (`naturalWidth === 0`). Borrar `preview.html` después.
- [ ] **Step 2: Vi3ion sobre la captura**: día arriba (justo tras nada, inicio del README), noche antes del pie, resto del README intacto, sin imágenes rotas.
- [ ] **Step 3: comprobación final de los APNG** (PIL): ambos 960×240, 88 frames, loop, tamaño total conjunto < 2.5 MB.
- [ ] **Step 4: listar commits pendientes**

```bash
git log --oneline -10
```

- [ ] **Step 5: traspaso al usuario** — recordarle que **el push es suyo** (regla permanente): hay commits locales sin pushear, incluido el revert previo de las escenas SVG (`0e2e973`) y los nuevos de este plan. **El agente NO ejecuta `git push`.**

---

## Contingencias

- **Dos templates `walk` en una receta fallan al compilar**: duplicar la receta por dirección (mismo archivo con `speed` negativo → `*-izq.poses.json`); generar con un script Python corto que lea la base y cambie el signo.
- **APNG > 2 MB por escena**: reducir escala a 4 (768×192, mantiene suavidad) — primera opción. Alternativa: todos los frames a 320 ms → 44 frames (~0.5 MB) a costa de más salto.
- **Rutas de `assets` en la escena no resuelven**: probar rutas relativas al archivo de escena (`../../../build/...`).
- **Orden de dibujo distinto al de la lista de instances**: usar el campo `sort` de instances (ver `scene.schema.json`) o reordenar.
- **Proporciones/estilo de personaje incorrectos**: iterar con Vi3ion + imágenes de referencia; el usuario es el árbitro final (pausas #1 y #2).
- **`pixelbolt render` rechaza un archivo**: las escenas deben pasar por `compile` primero; `render` solo acepta recetas.
- **Loop imperfecto (salto al reiniciar)**: revisar que TODAS las recetas tengan frames de 160 ms y que sus períodos dividan a 14080 (k ∈ {1,2,4,8,11,22,44,88} frames).