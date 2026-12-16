<template>
  <div class="blueprint">
    <svg
      class="blueprint-svg"
      viewBox="30 10 1475 335"
      preserveAspectRatio="xMidYMid meet"
      role="img"
      :aria-label="label"
    >
      <path
        v-for="([d, delay, dur, weight], i) in paths"
        :key="i"
        :d="d"
        pathLength="1"
        class="draw"
        :class="weightClass[weight]"
        :style="{ '--delay': delay + 's', '--dur': dur + 's' }"
      />
    </svg>
  </div>
</template>

<script setup>
// Linie wektoryzowane z rysunku profilu statku (bez napisów), patrz shipBlueprintPaths.js
import paths from './shipBlueprintPaths.js'

defineProps({
  label: { type: String, default: '' },
})

const weightClass = ['thin', '', 'main']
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
  padding: 16px 24px;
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
.draw {
  fill: none;
  stroke: #e3f1ff;
  stroke-width: 0.9;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-dasharray: 1;
  stroke-dashoffset: 1;
  animation: draw var(--dur) ease-in-out forwards var(--delay);
}
.draw.main {
  stroke: #ffffff;
  stroke-width: 1.3;
}
.draw.thin {
  stroke: rgba(214, 236, 255, 0.7);
  stroke-width: 0.7;
  animation-timing-function: linear;
}

@keyframes draw {
  to {
    stroke-dashoffset: 0;
  }
}

@media (prefers-reduced-motion: reduce) {
  .draw {
    animation: none;
    stroke-dashoffset: 0;
  }
}
@media (max-width: 600px) {
  .blueprint {
    padding: 8px;
    min-height: 120px;
  }
}
</style>
