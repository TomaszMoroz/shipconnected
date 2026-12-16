<template>
  <div ref="root" class="wave-reveal" aria-hidden="true">
    <svg v-if="active && w && h" class="wave-svg" :width="w" :height="h">
      <defs>
        <clipPath :id="ids.clip" clipPathUnits="userSpaceOnUse">
          <path :d="photoD" />
        </clipPath>
        <linearGradient
          :id="ids.front"
          gradientUnits="userSpaceOnUse"
          :x1="gradX - FRONT_BAND"
          :x2="gradX"
          y1="0"
          y2="0"
        >
          <stop offset="0" stop-color="#0277bd" stop-opacity="0.92" />
          <stop offset="0.65" stop-color="#29b6f6" stop-opacity="0.95" />
          <stop offset="1" stop-color="#b3e5fc" stop-opacity="1" />
        </linearGradient>
        <linearGradient
          :id="ids.back"
          gradientUnits="userSpaceOnUse"
          :x1="gradX - FRONT_BAND - BACK_BAND"
          :x2="gradX - FRONT_BAND"
          y1="0"
          y2="0"
        >
          <stop offset="0" stop-color="#01325e" stop-opacity="0.15" />
          <stop offset="0.5" stop-color="#014a85" stop-opacity="0.75" />
          <stop offset="1" stop-color="#0369a8" stop-opacity="0.92" />
        </linearGradient>
        <filter :id="ids.blur" x="-20%" y="-20%" width="140%" height="140%">
          <feGaussianBlur stdDeviation="4" />
        </filter>
      </defs>

      <image
        :href="src"
        x="0"
        y="0"
        :width="w"
        :height="h"
        preserveAspectRatio="xMidYMid slice"
        :clip-path="`url(#${ids.clip})`"
      />

      <g v-if="waving">
        <path :d="backD" :fill="`url(#${ids.back})`" />
        <path :d="frontD" :fill="`url(#${ids.front})`" />
        <!-- piana na grzbiecie -->
        <path :d="crestD" class="foam-glow" :filter="`url(#${ids.blur})`" />
        <path :d="crestD" class="foam-line" />
        <path :d="midCrestD" class="foam-thin" />
        <circle
          v-for="(b, i) in bubbles"
          :key="i"
          :cx="b.x"
          :cy="b.y"
          :r="b.r"
          class="bubble"
          :opacity="b.o"
        />
      </g>
    </svg>
  </div>
</template>

<script setup>
import { ref, watch, onMounted, onBeforeUnmount, useId } from 'vue'

const props = defineProps({
  src: { type: String, required: true },
  play: { type: Boolean, default: false },
  waveDuration: { type: Number, default: 2600 },
  holdDuration: { type: Number, default: 3500 },
})
const emit = defineEmits(['done'])

const uid = useId()
const ids = {
  clip: `wave-clip-${uid}`,
  front: `wave-front-${uid}`,
  back: `wave-back-${uid}`,
  blur: `wave-blur-${uid}`,
}

const FRONT_BAND = 70 // szerokość jasnej, turkusowej części fali (px)
const BACK_BAND = 110 // szerokość ciemniejszej wody za grzbietem (px)

const root = ref(null)
const w = ref(0)
const h = ref(0)
const active = ref(false)
const waving = ref(false)
const photoD = ref('')
const frontD = ref('')
const backD = ref('')
const crestD = ref('')
const midCrestD = ref('')
const gradX = ref(0)
const bubbles = ref([])

let ro
onMounted(() => {
  ro = new ResizeObserver(([e]) => {
    w.value = Math.round(e.contentRect.width)
    h.value = Math.round(e.contentRect.height)
  })
  ro.observe(root.value)
})

const ease = (t) => (t < 0.5 ? 2 * t * t : 1 - Math.pow(-2 * t + 2, 2) / 2)
const amp = () => Math.min(34, h.value * 0.13)

// Profil fali: ostre grzbiety skierowane w stronę ruchu + martwa fala + drobna falka
function edgeX(y, pos, t, k) {
  const H = h.value || 1
  const A = amp()
  const u = (y / H) * Math.PI * 2.2 + t * 1.3 + k
  const crest = Math.pow(1 - Math.abs(Math.sin(u)), 1.6)
  const swell = Math.sin((y / H) * Math.PI * 1.1 - t * 0.7 + k * 2)
  const chop = Math.sin((y / H) * Math.PI * 9 + t * 4.1 + k * 3)
  return pos + A * crest + A * 0.45 * swell + 3 * chop
}

function edge(pos, t, k) {
  const pts = []
  const step = 5
  for (let y = -step; y <= h.value + step; y += step) pts.push([edgeX(y, pos, t, k), y])
  return pts
}

const line = (pts) => pts.map(([x, y], i) => `${i ? 'L' : 'M'}${x.toFixed(1)} ${y}`).join('')
const reversed = (pts) =>
  pts
    .slice()
    .reverse()
    .map(([x, y]) => `L${x.toFixed(1)} ${y}`)
    .join('')
const band = (a, b) => line(a) + reversed(b) + 'Z'

function makeBubbles() {
  return Array.from({ length: 70 }, () => ({
    yy: Math.random(),
    off: -Math.random() * FRONT_BAND * 0.9 + 8,
    r: 0.8 + Math.random() * 3.2,
    sp: 0.6 + Math.random() * 1.8,
    ph: Math.random() * 6.28,
  }))
}
let bubbleSeed = []

// reveal=true: zdjęcie zostaje za falą; reveal=false: fala zabiera zdjęcie i odsłania kompas
function frame(pos, t, reveal) {
  const H = h.value
  const crest = edge(pos, t, 0)
  const mid = edge(pos - FRONT_BAND, t * 0.9, 1.7)
  const tail = edge(pos - FRONT_BAND - BACK_BAND, t * 0.8, 3.1)
  frontD.value = band(crest, mid)
  backD.value = band(mid, tail)
  crestD.value = line(crest)
  midCrestD.value = line(mid)
  gradX.value = pos + 10

  // Granica zdjęcia ukryta pod ciemną wodą za grzbietem
  const cut = edge(pos - FRONT_BAND - BACK_BAND * 0.45, t * 0.8, 3.1)
  const far = reveal ? -50 : w.value + 50
  photoD.value = `M${far} -10` + reversed(cut.slice().reverse()) + `L${far} ${H + 10}Z`

  bubbles.value = bubbleSeed.map((b) => {
    const y = b.yy * H + Math.sin(t * b.sp + b.ph) * 6
    const x = edgeX(y, pos, t, 0) + b.off + Math.sin(t * 2.3 * b.sp + b.ph) * 5
    const o = 0.35 + 0.55 * Math.abs(Math.sin(t * b.sp * 1.5 + b.ph))
    return { x, y, r: b.r, o }
  })
}

let raf = 0
let timer = 0

function runWave(reveal) {
  return new Promise((resolve) => {
    const A = amp() * 1.6
    const start = -A - 20
    const end = w.value + FRONT_BAND + BACK_BAND + A + 40
    bubbleSeed = makeBubbles()
    waving.value = true
    const t0 = performance.now()
    const tick = (now) => {
      const p = Math.min(1, (now - t0) / props.waveDuration)
      frame(start + (end - start) * ease(p), (now - t0) / 1000, reveal)
      if (p < 1) raf = requestAnimationFrame(tick)
      else {
        waving.value = false
        resolve()
      }
    }
    raf = requestAnimationFrame(tick)
  })
}

const wait = (ms) => new Promise((r) => (timer = setTimeout(r, ms)))

async function runSequence() {
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches || !w.value) {
    emit('done')
    return
  }
  photoD.value = ''
  active.value = true
  await runWave(true)
  photoD.value = `M-10 -10H${w.value + 10}V${h.value + 10}H-10Z`
  await wait(props.holdDuration)
  await runWave(false)
  active.value = false
  emit('done')
}

watch(
  () => props.play,
  (v) => v && runSequence(),
)

onBeforeUnmount(() => {
  ro?.disconnect()
  cancelAnimationFrame(raf)
  clearTimeout(timer)
})
</script>

<style scoped>
.wave-reveal {
  position: absolute;
  inset: 0;
  z-index: 2;
  pointer-events: none;
  overflow: hidden;
}
.wave-svg {
  position: absolute;
  inset: 0;
  display: block;
}
.foam-glow {
  fill: none;
  stroke: rgba(255, 255, 255, 0.75);
  stroke-width: 14;
  stroke-linejoin: round;
}
.foam-line {
  fill: none;
  stroke: #ffffff;
  stroke-width: 3;
  stroke-linejoin: round;
}
.foam-thin {
  fill: none;
  stroke: rgba(225, 245, 254, 0.55);
  stroke-width: 1.5;
  stroke-dasharray: 10 7 3 7;
}
.bubble {
  fill: #ffffff;
}
</style>
