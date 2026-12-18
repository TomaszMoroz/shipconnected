<template>
  <div class="blueprint">
    <svg
      class="blueprint-svg"
      :viewBox="`${VB.x} ${VB.y} ${VB.w} ${VB.h}`"
      preserveAspectRatio="xMidYMid meet"
      role="img"
      :aria-label="label"
    >
      <!-- 1. Geometria konstrukcyjna: linia bazowa, wodnica, pioniony, wręgi -->
      <g class="construction" :style="{ '--dim-at': T.end + 's' }">
        <line
          v-for="s in stations"
          :key="'st' + s.i"
          class="cl cl-v station"
          :x1="s.x"
          :x2="s.x"
          :y1="TOP"
          :y2="BL"
          :style="{ '--delay': s.delay + 's' }"
        />
        <line
          v-for="s in stations"
          :key="'tk' + s.i"
          class="tick cl-v"
          :x1="s.x"
          :x2="s.x"
          :y1="BL"
          :y2="BL + (s.i % 5 ? 4 : 8)"
          :style="{ '--delay': s.delay + 's' }"
        />
        <text
          v-for="s in stations.filter((s) => s.label)"
          :key="'sn' + s.i"
          class="lbl"
          :x="s.x"
          :y="BL + 17"
          text-anchor="middle"
          :style="{ '--delay': s.delay + 0.2 + 's' }"
        >
          {{ s.i }}
        </text>

        <line
          class="cl cl-h"
          :x1="VB.x + 6"
          :x2="VB.x + VB.w - 6"
          :y1="BL"
          :y2="BL"
          style="--delay: 0s"
        />
        <line
          class="cl cl-h"
          :x1="VB.x + 6"
          :x2="VB.x + VB.w - 6"
          :y1="DWL"
          :y2="DWL"
          style="--delay: 0.15s"
        />
        <line
          class="cl cl-v perp"
          :x1="AP"
          :x2="AP"
          :y1="TOP - 6"
          :y2="DIM_Y + 6"
          style="--delay: 0.3s"
        />
        <line
          class="cl cl-v perp"
          :x1="FP"
          :x2="FP"
          :y1="TOP - 6"
          :y2="DIM_Y + 6"
          style="--delay: 0.4s"
        />

        <text class="lbl" :x="VB.x + VB.w - 8" :y="BL - 4" text-anchor="end" style="--delay: 0.6s">
          BL
        </text>
        <text class="lbl" :x="VB.x + VB.w - 8" :y="DWL - 4" text-anchor="end" style="--delay: 0.7s">
          DWL
        </text>
        <text class="lbl" :x="AP" :y="TOP - 10" text-anchor="middle" style="--delay: 0.8s">AP</text>
        <text class="lbl" :x="FP" :y="TOP - 10" text-anchor="middle" style="--delay: 0.9s">FP</text>
      </g>

      <!-- 2. Rysunek statku: kontur → konstrukcja → detale -->
      <path
        v-for="(p, i) in items"
        :key="i"
        :d="p.d"
        pathLength="1"
        class="draw"
        :class="weightClass[p.weight]"
        :style="{ '--delay': p.delay.toFixed(3) + 's', '--dur': p.dur.toFixed(3) + 's' }"
      />

      <!-- 3. Wymiarowanie długości całkowitej -->
      <g class="dimension">
        <path
          v-for="(d, i) in dimPaths"
          :key="'dm' + i"
          :d="d"
          pathLength="1"
          class="draw dim"
          :style="{ '--delay': T.end + i * 0.05 + 's', '--dur': '0.6s' }"
        />
        <text
          class="lbl dim-lbl"
          :x="MID"
          :y="DIM_Y + 4"
          text-anchor="middle"
          :style="{ '--delay': T.end + 0.4 + 's' }"
        >
          LOA
        </text>
      </g>

      <!-- 4. Kursor CAD prowadzący pióro -->
      <g v-if="!reduced" ref="cursor" class="cursor">
        <line ref="cH" class="cross" :x1="VB.x" :x2="VB.x + VB.w" y1="0" y2="0" />
        <line ref="cV" class="cross" x1="0" x2="0" :y1="VB.y" :y2="VB.y + VB.h" />
        <rect ref="cBox" class="pick" width="8" height="8" />
        <text ref="cTxt" class="readout" />
      </g>
    </svg>
  </div>
</template>

<script setup>
// Linie wektoryzowane z rysunku profilu statku (bez napisów), patrz shipBlueprintPaths.js
import { ref, onMounted, onBeforeUnmount } from 'vue'
import raw from './shipBlueprintPaths.js'

defineProps({
  label: { type: String, default: '' },
})

// Układ rysunku (współrzędne jak w shipBlueprintPaths.js)
const VB = { x: 0, y: -14, w: 1530, h: 392 }
const BL = 331.5 // linia bazowa (stępka)
const DWL = 269 // wodnica konstrukcyjna
const AP = 54.5 // pion rufowy
const FP = 1470 // pion dziobowy
const MID = (AP + FP) / 2
const TOP = 12
const DIM_Y = 364
const X0 = 38
const X1 = 1473

const weightClass = ['thin', '', 'main']

function build(pts) {
  const cum = [0]
  for (let i = 1; i < pts.length; i++) {
    cum.push(cum[i - 1] + Math.hypot(pts[i][0] - pts[i - 1][0], pts[i][1] - pts[i - 1][1]))
  }
  const d = pts.map(([x, y], i) => `${i ? 'L' : 'M'}${x} ${y}`).join('')
  return { d, pts, cum, len: cum[cum.length - 1] || 0.001 }
}

function parse(d) {
  const n = d.match(/-?[\d.]+/g).map(Number)
  const pts = []
  for (let i = 0; i + 1 < n.length; i += 2) pts.push([n[i], n[i + 1]])
  return pts
}

// Pozycja na przekątnej rysunku: 0 = lewy górny róg, 1 = prawy dolny
const diag = ([x, y]) => ((x - X0) / (X1 - X0) + (y - TOP) / (BL - TOP)) / 2

const items = raw.map(([d, , , weight]) => {
  let pts = parse(d)
  if (weight > 0) {
    // linie główne kreślone od końca bliższego lewemu górnemu rogowi
    if (diag(pts[pts.length - 1]) < diag(pts[0])) pts = pts.slice().reverse()
  } else if (pts[pts.length - 1][0] > pts[0][0]) {
    // detale kreślone od prawej do lewej
    pts = pts.slice().reverse()
  }
  return { weight, ...build(pts), delay: 0, dur: 0 }
})

// Harmonogram (s): konstrukcja → linie główne (front po przekątnej ↘) → detale (front ← od dziobu) → wymiar
const MAIN_START = 1.4
const MAIN_SPAN = 2.6 // czas przejścia frontu przez przekątną
const PEN_SPEED = 900 // jednostki rysunku na sekundę
const SWEEP = 2.2

const pen = items.filter((p) => p.weight > 0)
for (const p of pen) {
  p.delay = MAIN_START + diag(p.pts[0]) * MAIN_SPAN
  p.dur = Math.max(0.15, p.len / PEN_SPEED)
}
pen.sort((a, b) => a.delay - b.delay)
const mainEnd = Math.max(...pen.map((p) => p.delay + p.dur))

const details = items.filter((p) => p.weight === 0)
const detailsStart = mainEnd + 0.15
for (const p of details) {
  p.delay = detailsStart + ((X1 - p.pts[0][0]) / (X1 - X0)) * SWEEP
  p.dur = Math.min(0.5, Math.max(0.12, p.len / 350))
}
details.sort((a, b) => a.delay - b.delay)

const T = {
  outline: MAIN_START,
  details: detailsStart,
  sweep: SWEEP,
  end: detailsStart + SWEEP + 0.4,
}

const stations = Array.from({ length: 21 }, (_, i) => ({
  i,
  x: AP + ((FP - AP) / 20) * i,
  delay: 0.5 + i * 0.045,
  label: i % 5 === 0 && i !== 10,
}))

const A = 7 // grot strzałki wymiarowej
const dimPaths = [
  `M${AP} ${DIM_Y}L${MID - 26} ${DIM_Y}`,
  `M${FP} ${DIM_Y}L${MID + 26} ${DIM_Y}`,
  `M${AP + A * 1.8} ${DIM_Y - A / 2}L${AP} ${DIM_Y}L${AP + A * 1.8} ${DIM_Y + A / 2}`,
  `M${FP - A * 1.8} ${DIM_Y - A / 2}L${FP} ${DIM_Y}L${FP - A * 1.8} ${DIM_Y + A / 2}`,
]

function pointAt(p, f) {
  const target = Math.max(0, Math.min(1, f)) * p.len
  const { pts, cum } = p
  let i = 1
  while (i < cum.length - 1 && cum[i] < target) i++
  const seg = cum[i] - cum[i - 1] || 1
  const k = Math.max(0, Math.min(1, (target - cum[i - 1]) / seg))
  return [
    pts[i - 1][0] + (pts[i][0] - pts[i - 1][0]) * k,
    pts[i - 1][1] + (pts[i][1] - pts[i - 1][1]) * k,
  ]
}

// Kursor CAD: aktualizowany bezpośrednio w DOM (bez reaktywności) dla płynności
const reduced =
  typeof window !== 'undefined' && window.matchMedia('(prefers-reduced-motion: reduce)').matches
const cursor = ref(null)
const cH = ref(null)
const cV = ref(null)
const cBox = ref(null)
const cTxt = ref(null)

let raf = 0
let t0 = 0
let penIdx = 0
let detIdx = 0
let cx = X0
let cy = BL

function place(x, y, alpha) {
  cH.value.setAttribute('y1', y)
  cH.value.setAttribute('y2', y)
  cV.value.setAttribute('x1', x)
  cV.value.setAttribute('x2', x)
  cBox.value.setAttribute('x', x - 4)
  cBox.value.setAttribute('y', y - 4)
  const right = x > VB.x + VB.w - 190
  const txt = cTxt.value
  txt.setAttribute('x', right ? x - 10 : x + 10)
  txt.setAttribute('y', y < 30 ? y + 20 : y - 10)
  txt.setAttribute('text-anchor', right ? 'end' : 'start')
  txt.textContent = `X ${(x - AP).toFixed(1).padStart(7, '0')}  Y ${(BL - y).toFixed(1).padStart(6, '0')}`
  cursor.value.style.opacity = alpha
}

function tick(now) {
  const t = (now - t0) / 1000
  let x = cx
  let y = cy
  let alpha = 1

  if (t < 0.7) {
    // kreślenie linii bazowej
    x = VB.x + 6 + (VB.w - 12) * (t / 0.7)
    y = BL
  } else if (t < T.outline) {
    // przejazd do początku konturu
    const [sx, sy] = pen[0].pts[0]
    const k = (t - 0.7) / (T.outline - 0.7)
    const e = k * k * (3 - 2 * k)
    x = VB.x + VB.w - 6 + (sx - (VB.x + VB.w - 6)) * e
    y = BL + (sy - BL) * e
  } else if (t < T.details) {
    // kursor prowadzi pióro ostatnio rozpoczętej linii; wygładzony, by nie skakał
    while (penIdx < pen.length - 1 && pen[penIdx + 1].delay <= t) penIdx++
    const p = pen[penIdx]
    const [px, py] = pointAt(p, (t - p.delay) / p.dur)
    x = cx + (px - cx) * 0.25
    y = cy + (py - cy) * 0.25
  } else if (t < T.end) {
    // przemiatanie detali od prawej do lewej: X jedzie równo, Y podąża za ostatnio kreśloną linią
    x = X1 - Math.min(1, (t - T.details) / T.sweep) * (X1 - X0)
    while (detIdx < details.length - 1 && details[detIdx + 1].delay <= t) detIdx++
    const target = details[detIdx].pts[0][1]
    y = cy + (target - cy) * 0.12
  } else {
    alpha = Math.max(0, 1 - (t - T.end) / 0.6)
  }

  cx = x
  cy = y
  place(x, y, alpha)
  if (alpha > 0) raf = requestAnimationFrame(tick)
}

onMounted(() => {
  if (reduced) return
  t0 = performance.now()
  raf = requestAnimationFrame(tick)
})
onBeforeUnmount(() => cancelAnimationFrame(raf))
</script>

<style scoped>
.blueprint {
  width: 100%;
  height: 100%;
  min-height: 220px;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  padding: 12px 24px;
  background-color: #0b2a52;
  background-image:
    linear-gradient(rgba(173, 216, 255, 0.12) 1px, transparent 1px),
    linear-gradient(90deg, rgba(173, 216, 255, 0.12) 1px, transparent 1px),
    linear-gradient(rgba(173, 216, 255, 0.05) 1px, transparent 1px),
    linear-gradient(90deg, rgba(173, 216, 255, 0.05) 1px, transparent 1px),
    radial-gradient(ellipse at center, #154683 0%, #0b2a52 75%);
  background-size:
    100px 100px,
    100px 100px,
    20px 20px,
    20px 20px,
    100% 100%;
  background-position: center;
}
.blueprint-svg {
  width: 100%;
  height: 100%;
  max-width: 1500px;
}

/* --- linie konstrukcyjne --- */
.construction {
  animation: dim 0.8s ease forwards var(--dim-at);
}
.cl {
  stroke: rgba(125, 211, 252, 0.75);
  stroke-width: 0.7;
  stroke-dasharray: 26 4 3 4;
  transform-box: fill-box;
}
.cl-h {
  transform: scaleX(0);
  transform-origin: left center;
  animation: grow-x 0.7s linear forwards var(--delay);
}
.cl-v {
  transform: scaleY(0);
  transform-origin: center top;
  transform-box: fill-box;
  animation: grow-y 0.45s linear forwards var(--delay);
}
.station {
  stroke: rgba(125, 211, 252, 0.28);
  stroke-dasharray: 2 5;
}
.tick {
  stroke: rgba(125, 211, 252, 0.8);
  stroke-width: 0.8;
}
.lbl {
  fill: rgba(186, 230, 253, 0.9);
  font-family: 'Roboto Mono', ui-monospace, Menlo, Consolas, monospace;
  font-size: 11px;
  letter-spacing: 1px;
  opacity: 0;
  animation: fade-in 0.4s ease forwards var(--delay);
}

/* --- kreślenie (stała prędkość pióra, jak ploter) --- */
.draw {
  fill: none;
  stroke: #e3f1ff;
  stroke-width: 0.9;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-dasharray: 1;
  stroke-dashoffset: 1;
  animation: draw var(--dur) linear forwards var(--delay);
}
.draw.main {
  stroke: #ffffff;
  stroke-width: 1.4;
}
.draw.thin {
  stroke: rgba(214, 236, 255, 0.7);
  stroke-width: 0.7;
}
.draw.dim {
  stroke: rgba(125, 211, 252, 0.9);
  stroke-width: 0.8;
}
.dim-lbl {
  font-size: 12px;
  letter-spacing: 3px;
}

/* --- kursor CAD --- */
.cursor {
  pointer-events: none;
}
.cross {
  stroke: rgba(56, 189, 248, 0.45);
  stroke-width: 0.6;
}
.pick {
  fill: none;
  stroke: #7dd3fc;
  stroke-width: 1;
}
.readout {
  fill: #7dd3fc;
  font-family: 'Roboto Mono', ui-monospace, Menlo, Consolas, monospace;
  font-size: 10px;
  letter-spacing: 0.5px;
}

@keyframes draw {
  to {
    stroke-dashoffset: 0;
  }
}
@keyframes grow-x {
  to {
    transform: scaleX(1);
  }
}
@keyframes grow-y {
  to {
    transform: scaleY(1);
  }
}
@keyframes fade-in {
  to {
    opacity: 1;
  }
}
@keyframes dim {
  to {
    opacity: 0.45;
  }
}

@media (prefers-reduced-motion: reduce) {
  .draw,
  .cl-h,
  .cl-v,
  .lbl,
  .construction {
    animation: none;
    stroke-dashoffset: 0;
    transform: none;
    opacity: 1;
  }
  .construction {
    opacity: 0.45;
  }
}
@media (max-width: 600px) {
  .blueprint {
    padding: 8px;
    min-height: 120px;
  }
  .readout {
    display: none;
  }
}
</style>
