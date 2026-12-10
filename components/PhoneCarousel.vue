<template>
  <div class="flex flex-col items-center" @mouseenter="paused = true" @mouseleave="paused = false">
    <!-- Le cadre du téléphone est déjà dans chaque image -->
    <div class="relative w-52 sm:w-60 drop-shadow-2xl" :style="{ aspectRatio: ratio }">
      <img v-for="(s, i) in slides" :key="s.src" :src="asset(s.src)" :alt="s.alt || s.label"
        :loading="i === 0 ? 'eager' : 'lazy'" decoding="async"
        class="absolute inset-0 w-full h-full transition-opacity duration-700"
        :class="i === current ? 'opacity-100' : 'opacity-0'" />
    </div>
    <p class="mt-6 h-5 font-mono text-[11px] uppercase tracking-wider text-brand-mid text-center">{{ slides[current].label }}</p>
    <div class="mt-3 flex items-center gap-2.5">
      <button v-for="(s, i) in slides" :key="'d' + i" type="button" @click="go(i)"
        :aria-label="'Voir : ' + s.label" :aria-current="i === current"
        class="h-2 rounded-full transition-all"
        :class="i === current ? 'w-6 bg-brand-orange' : 'w-2 bg-brand-dark/20 hover:bg-brand-dark/40'"></button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const props = defineProps({
  slides: { type: Array, required: true },
  interval: { type: Number, default: 4500 },
  ratio: { type: String, default: '700 / 1506' },
})
const current = ref(0)
const paused = ref(false)
let timer = null
function go(i) { current.value = i }
onMounted(() => {
  const reduce = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches
  if (reduce) return
  timer = setInterval(() => { if (!paused.value) current.value = (current.value + 1) % props.slides.length }, props.interval)
})
onBeforeUnmount(() => { if (timer) clearInterval(timer) })
</script>
