# Plan de implementación: escenas animadas OMORI

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Añadir al README del perfil dos SVG pixel-art animados estilo OMORI (día y noche) con el grupo caminando — Lira al frente —, sustituyendo el banner superior y cerrando el perfil antes del pie.

**Architecture:** Dos archivos SVG autocontenidos en `assets/` (sin refs externas, animación solo SMIL), referenciados desde `README.md` con rutas relativas vía `![]()`. La verificación es visual: captura de fotogramas con Playwright/chromium en tiempos reales + diff de píxeles, y un render de página completa al final.

**Tech Stack:** SVG + SMIL (`<animate>`, `<animateTransform>`), Playwright (caché npx) + `/usr/bin/chromium`, Python/PIL para diffs.

**Spec:** `docs/superpowers/specs/2026-12-24-omori-escenas-animadas-design.md`

## Global Constraints

- **No hacer push**: el usuario pushea; solo commits locales.
- README sin `<svg>` inline, sin `<script>`, sin `<style>`, sin `style=`.
- SVGs autocontenidos: sin fuentes/imágenes/CSS externas; animación **solo SMIL** (nada de `@keyframes` ni JS).
- `shape-rendering="crispEdges"`, coordenadas enteras.
- Cada SVG ≤ ~60 KB (`wc -c`).
- Lienzo común: `960×240`, `viewBox="0 0 960 240"`.
- Ciclos: paso 0.6 s; suelo 4 s; nubes 16 s; estrellas 1.8–3.2 s. (Refina el «loop ~14 s» del spec: ciclos independientes por elemento; un loop global no aporta.)
- Commits convencionales en español, uno por tarea.

## Review Focus

1. SVG malformado → GitHub muestra imagen rota. Test: parse XML en cada tarea de SVG.
2. SMIL sin moverse (typo en `values`/`dur`) → escena estática. Test: diff de fotogramas `maxdiff > 10` entre t=0 y t=300.
3. Personajes flotando/recortados o fuera del lienzo → Test: revisión visual del fotograma (Vi3ion) + presencia de píxeles en la franja del suelo.
4. Rutas relativas rotas tras editar el README → Test: captura full-page con 0 imágenes rotas (`naturalWidth === 0`).
5. SVGs demasiado pesados → Test: `wc -c` ≤ 60000.

---

### Task 1: Herramientas de verificación de animación

**Files:**
- Create: `/tmp/opencode/anim-frames.js` (fuera del repo)
- Create: `/tmp/opencode/anim-check.py` (fuera del repo)

**Interfaces:**
- Produces: `NODE_PATH=... node /tmp/opencode/anim-frames.js <svg> <outDir> <t0,t1,...>` escribe `frame-<t>.png` (viewport 960×240, `file://`). `python3 /tmp/opencode/anim-check.py <f1> <f2> [...]` imprime `frame i->i+1: maxdiff=N moved=true/false`.

- [ ] **Step 1: escribir `/tmp/opencode/anim-frames.js`**

```js
const path = require('path');
let pw;
try { pw = require('playwright'); } catch (e) { pw = require('playwright-core'); }
(async () => {
  const [,, file, outDir, times] = process.argv;
  const browser = await pw.chromium.launch({ executablePath: '/usr/bin/chromium', args: ['--no-sandbox', '--disable-gpu'] });
  const page = await browser.newPage({ viewport: { width: 960, height: 240 } });
  await page.goto('file://' + path.resolve(file));
  let prev = 0;
  for (const t of times.split(',').map(Number)) {
    await page.waitForTimeout(t - prev); prev = t;
    await page.screenshot({ path: path.join(outDir, `frame-${t}.png`) });
  }
  await browser.close();
  console.log('ok', outDir);
})().catch(e => { console.error('FAIL:', e.message.split('\n')[0]); process.exit(1); });
```

- [ ] **Step 2: escribir `/tmp/opencode/anim-check.py`**

```python
import sys
from PIL import Image, ImageChops
imgs = [Image.open(p).convert('RGB') for p in sys.argv[1:]]
for i in range(len(imgs) - 1):
    diff = ImageChops.difference(imgs[i], imgs[i + 1])
    m = max(mx for _, mx in diff.getextrema())
    print(f'frame {i}->{i+1}: maxdiff={m} moved={diff.getbbox() is not None}')
```

- [ ] **Step 3: autotest con SVG scratch**

Crear `/tmp/opencode/scratch.svg`:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 960 240" shape-rendering="crispEdges">
  <rect width="960" height="240" fill="#fff"/>
  <rect x="100" y="100" width="40" height="40" fill="#000">
    <animateTransform attributeName="transform" type="translate" values="0 0;400 0" dur="0.6s" repeatCount="indefinite"/>
  </rect>
</svg>
```

Run:
```bash
mkdir -p /tmp/opencode/frames
NODE_PATH=/home/lira/.npm/_npx/e41f203b7505f1fb/node_modules node /tmp/opencode/anim-frames.js /tmp/opencode/scratch.svg /tmp/opencode/frames 0,300
python3 /tmp/opencode/anim-check.py /tmp/opencode/frames/frame-0.png /tmp/opencode/frames/frame-300.png
```
Expected: `maxdiff>50 moved=True`.

- [ ] **Step 4: sin commit** (herramientas fuera del repo).

---

### Task 2: Escena de día — fondo y suelo

**Files:**
- Create: `assets/omori-dia.svg`

**Interfaces:**
- Produces: raíz `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 960 240" shape-rendering="crispEdges">`; cielo rect 960×190 `#B4E7B8`; suelo rect y=190 h=50 `#E9A8C9`; grupo `#suelo` con franjas `#D887B2` (rects 40×6 en y=214, cada 80 px desde x=-80 hasta 1040) con `<animateTransform type="translate" values="0 0;-80 0" dur="4s" repeatCount="indefinite"/>`; sol rect 40×40 `#FFE9A0` en (820,30); tres nubes `#F8FBF5` (rects 60×14 + 30×10 apilados) en (200,40), (600,70) y (1000,55) — la separación (400 px) iguala el desplazamiento para que el wrap sea invisible —, dentro de un único grupo con `<animateTransform type="translate" values="0 0;-400 0" dur="16s" repeatCount="indefinite"/>`.
- Línea de pies de personajes: **y=210** (la usan las Tasks 3 y 4).

- [ ] **Step 1: crear `assets/omori-dia.svg`** con el fondo, sol, nubes y suelo según los valores exactos de Interfaces.
- [ ] **Step 2: verificar**

```bash
python3 -c "import xml.etree.ElementTree as ET; ET.parse('assets/omori-dia.svg'); print('xml ok')"
wc -c assets/omori-dia.svg   # ≤ 60000
NODE_PATH=/home/lira/.npm/_npx/e41f203b7505f1fb/node_modules node /tmp/opencode/anim-frames.js assets/omori-dia.svg /tmp/opencode/frames 0,2000
python3 /tmp/opencode/anim-check.py /tmp/opencode/frames/frame-0.png /tmp/opencode/frames/frame-2000.png
```
Expected: `xml ok`; `maxdiff>10` (franjas y nubes se movieron).
- [ ] **Step 3: commit**

```bash
git add assets/omori-dia.svg
git commit -m "feat: escena de día — cielo, sol, nubes y suelo desplazable"
```

---

### Task 3: Personajes de día (Lira al frente)

**Files:**
- Modify: `assets/omori-dia.svg`

**Interfaces:**
- Consumes: lienzo y `#suelo` de Task 2; línea de pies y=210.
- Produces: seis grupos `<g id="char-…">` con el ciclo de paso de abajo, en orden de fila (día, caminando a la derecha → el frente va a la derecha): `char-lira` x=640, `char-kel` x=545, `char-hero` x=455, `char-aubrey` x=365, `char-omori` x=275, `char-basil` x=185.

**Ciclo de paso (patrón exacto para cada personaje):**

```svg
<g id="char-X" transform="translate(X,210)">
  <g>
    <animateTransform attributeName="transform" type="translate" values="0 0;0 -2;0 0;0 -2;0 0" dur="0.6s" repeatCount="indefinite"/>
    <!-- torso, cabeza, brazos: rects estáticos -->
    <g>
      <animateTransform attributeName="transform" type="translate" values="0 0;3 0;0 0;-3 0;0 0" dur="0.6s" repeatCount="indefinite"/>
      <rect .../> <!-- pierna A -->
    </g>
    <g>
      <animateTransform attributeName="transform" type="translate" values="0 0;-3 0;0 0;3 0;0 0" dur="0.6s" repeatCount="indefinite"/>
      <rect .../> <!-- pierna B, fase opuesta -->
    </g>
  </g>
</g>
```

**Estilo de personaje (fan-art, estilo referencia OMORI):** frente vista, ~12×24 píxeles de arte a escala S=3 (≈36×72 px), contorno negro `#141414`, cabeza ≈ mitad de la altura, paleta por personaje:

- **lira** (self-insert): gorra **hacia atrás** = corona `#2B2B2B` con banda frontal `#5A5A5A` y hebilla `#9A9A9A` (2×1), **sin** ala en la cara; bowl cut `#141414` con patillas hasta la mandíbula; cara `#F4E7CE` con ojos entrecerrados `#141414` (2×1 cada uno) y boca 1×1 `#8A6A52`; camisa de cuadros 2×2 alternando `#EFEFEF`/`#1F1F1F`; pants `#3A3A3A`; zapatos `#EFEFEF`.
- **omori**: pelo `#141414`, cara `#F7F3EA`, camiseta `#EFEFEF`, shorts `#1F1F1F`, zapatos `#EFEFEF`.
- **kel**: pelo `#8A5A3A`, piel `#F2D3B0`, camiseta `#EFEFEF` con franja `#D9534F`, shorts `#4A6FA5`, zapatos `#EFEFEF`.
- **hero**: pelo `#6A4A2A`, piel `#F2D3B0`, jersey `#E4C55A`, pants `#4A4A6A`, zapatos `#EFEFEF`.
- **aubrey**: pelo largo `#8A4A3A`, piel `#F2D3B0`, top `#2A2A2A`, falda `#3A3A3A`, zapatos `#EFEFEF`.
- **basil**: pelo `#C9A06A`, piel `#F2D3B0`, camiseta `#EFEFEF`, shorts `#C9B08A`, zapatos `#EFEFEF`.

(Ajustes de peinados/ropa contra las fotos de referencia son bienvenidos; la paleta de arriba manda.)

- [ ] **Step 1: dibujar `char-lira`** con el ciclo de paso y su spec (gorra atrás al frente de la fila = x=640).
- [ ] **Step 2: dibujar los otros cinco** con el mismo patrón y sus paletas, en los x indicados.
- [ ] **Step 3: verificar**

```bash
python3 -c "import xml.etree.ElementTree as ET; ET.parse('assets/omori-dia.svg'); print('xml ok')"
wc -c assets/omori-dia.svg
NODE_PATH=/home/lira/.npm/_npx/e41f203b7505f1fb/node_modules node /tmp/opencode/anim-frames.js assets/omori-dia.svg /tmp/opencode/frames 0,300
python3 /tmp/opencode/anim-check.py /tmp/opencode/frames/frame-0.png /tmp/opencode/frames/frame-300.png
```
Expected: `xml ok`, `maxdiff>10`; y revisión visual del fotograma con Vi3ion: seis personajes de pie sobre el suelo, sin solaparse entre sí ni salir del lienzo.
- [ ] **Step 4: commit**

```bash
git add assets/omori-dia.svg
git commit -m "feat: personajes caminando en la escena de día, Lira al frente"
```

---

### Task 4: Escena de noche (extra cuidado)

**Files:**
- Create: `assets/omori-noche.svg`

**Interfaces:**
- Consumes: patrón de ciclo de paso de Task 3 (copiar los seis grupos tal cual).
- Produces: misma raíz 960×240; cielo superior `#241543` (960×190) + banda `#3A2A68` (y=120 h=70); suelo `#17102E` (y=190 h=50) con hojas `#1E1638`; estrellas `#FFF7C0` (10 rects de 2×2/3×3) cada una con `<animate attributeName="opacity" values="1;0.2;1" dur="1.8s…3.2s" repeatCount="indefinite"/>` y `begin` escalonado; luna `#F5EFC9` 32×32 en (120,40); gato `#0E0A1E` (silueta sentada) en (760,150) con gota `#7FD8FF` 2×3 que cae: `<animateTransform type="translate" values="0 0;0 40" dur="2.5s" repeatCount="indefinite"/>` + `<animate attributeName="opacity" values="1;1;0" dur="2.5s" repeatCount="indefinite"/>`; `#suelo` con `<animateTransform type="translate" values="-80 0;0 0" dur="4s" repeatCount="indefinite"/>` (derecha = camina a la izquierda).

**Fila de noche (el frente va a la izquierda):** `char-lira` x=180, `char-basil` x=270, `char-omori` x=360, `char-aubrey` x=450, `char-hero` x=545, `char-kel` x=640.

- [ ] **Step 1: crear `assets/omori-noche.svg`** con cielo, estrellas titilantes, luna y suelo desplazable.
- [ ] **Step 2: añadir el gato goteando** (easter egg de la referencia).
- [ ] **Step 3: copiar los seis grupos de personaje** desde `omori-dia.svg` (misma vista frontal; la dirección la marca el suelo) en los x de arriba, línea de pies y=210.
- [ ] **Step 4: verificar**

```bash
python3 -c "import xml.etree.ElementTree as ET; ET.parse('assets/omori-noche.svg'); print('xml ok')"
wc -c assets/omori-noche.svg
NODE_PATH=/home/lira/.npm/_npx/e41f203b7505f1fb/node_modules node /tmp/opencode/anim-frames.js assets/omori-noche.svg /tmp/opencode/frames 0,1500,3000
python3 /tmp/opencode/anim-check.py /tmp/opencode/frames/frame-0.png /tmp/opencode/frames/frame-1500.png /tmp/opencode/frames/frame-1500.png /tmp/opencode/frames/frame-3000.png
```
Expected: `xml ok`; `maxdiff>10` en ambos saltos (estrellas + suelo + gota); revisión visual con Vi3ion.
- [ ] **Step 5: commit**

```bash
git add assets/omori-noche.svg
git commit -m "feat: escena de noche — estrellas, luna, gato goteando y grupo a la izquierda"
```

---

### Task 5: Integración en el README + verificación completa

**Files:**
- Modify: `README.md`

- [ ] **Step 1: sustituir el banner** — reemplazar el bloque actual:

```html
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=120&section=header" width="100%" alt=""/>
</div>
```

por:

```html
<div align="center">
  <img src="./assets/omori-dia.svg" width="100%" alt="El grupo de Omori caminando hacia la derecha con Lira al frente, de día"/>
</div>
```

- [ ] **Step 2: insertar la escena de noche** justo antes de la línea `---` que precede al contador de visitas:

```html
<img src="./assets/omori-noche.svg" width="100%" alt="El grupo caminando hacia la izquierda bajo un cielo morado de noche"/>
```

- [ ] **Step 3: render local de página completa** — crear `/tmp/opencode/preview.py` que lea `README.md`, convierta `![alt](ruta)` → `<img src="ruta" alt="alt">` (antes del parser, porque el markdown no parsea dentro de `<div>`), renderice con `markdown` + github-markdown-css (CDN) y escriba `preview.html` en la **raíz del repo** (para que las rutas relativas de `assets/` resuelvan). Servir/abrir:

```bash
cd /home/lira/Documentos/GitHub/TapuLira-afk && python3 /tmp/opencode/preview.py
NODE_PATH=/home/lira/.npm/_npx/e41f203b7505f1fb/node_modules node -e "
let pw; try { pw = require('playwright'); } catch (e) { pw = require('playwright-core'); }
(async () => {
  const b = await pw.chromium.launch({ executablePath: '/usr/bin/chromium', args: ['--no-sandbox','--disable-gpu'] });
  const p = await b.newPage({ viewport: { width: 1280, height: 900 } });
  await p.goto('file:///home/lira/Documentos/GitHub/TapuLira-afk/preview.html', { waitUntil: 'networkidle' });
  await p.waitForTimeout(4000);
  const broken = await p.evaluate(() => [...document.images].filter(i => i.naturalWidth === 0).map(i => i.src));
  await p.screenshot({ path: '/tmp/opencode/profile-omori.png', fullPage: true });
  console.log('broken:', JSON.stringify(broken));
  await b.close();
})().catch(e => { console.error('FAIL:', e.message); process.exit(1); });"
rm preview.html
```
Expected: `broken: []` (0 imágenes rotas) y la captura muestra día arriba, noche antes del pie.
- [ ] **Step 4: revisión visual final con Vi3ion** sobre `/tmp/opencode/profile-omori.png`: ambas escenas visibles y animables, orden correcto (día al principio, noche al final), resto del README intacto.
- [ ] **Step 5: commit**

```bash
git add README.md
git commit -m "feat: escenas OMORI en el README — día al inicio, noche al final"
```

- [ ] **Step 6: recordar al usuario** que el push es suyo (commits locales pendientes en `main`).