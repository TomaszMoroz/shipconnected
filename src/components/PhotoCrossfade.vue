<template>
  <div class="photo-crossfade" :class="{ visible }" aria-hidden="true">
    <img :src="src" alt="" class="photo" />
  </div>
</template>

<script setup>
// Zdjęcie nakładane na kompas: płynnie się pojawia, zostaje chwilę i znika (kompas → zdjęcie → kompas)
import { ref, watch, onBeforeUnmount } from 'vue'

const props = defineProps({
  src: { type: String, required: true },
  play: { type: Boolean, default: false },
  fadeDuration: { type: Number, default: 1400 },
  holdDuration: { type: Number, default: 4000 },
})
const emit = defineEmits(['done'])

const visible = ref(false)
let timer = 0
const wait = (ms) => new Promise((r) => (timer = setTimeout(r, ms)))

async function run() {
  visible.value = true
  await wait(props.fadeDuration + props.holdDuration)
  visible.value = false
  await wait(props.fadeDuration)
  emit('done')
}

watch(
  () => props.play,
  (v) => v && run(),
)

onBeforeUnmount(() => clearTimeout(timer))
</script>

<style scoped>
.photo-crossfade {
  position: absolute;
  inset: 0;
  z-index: 2;
  pointer-events: none;
  opacity: 0;
  transition: opacity v-bind('props.fadeDuration + "ms"') ease-in-out;
}
.photo-crossfade.visible {
  opacity: 1;
}
.photo {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}
@media (prefers-reduced-motion: reduce) {
  .photo-crossfade {
    transition: none;
  }
}
</style>
