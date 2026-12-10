<template>
  <div class="flex flex-col items-center" @mouseenter="paused = true" @mouseleave="paused = false">
    <!-- Le cadre du téléphone est déjà dans chaque image -->
    <div class="relative group/car w-52 sm:w-60 drop-shadow-2xl select-none cursor-grab active:cursor-grabbing" :style="{ aspectRatio: ratio, touchAction: 'pan-y' }" @pointerdown="down" @pointerup="up" @pointercancel="startX = null" @dragstart.prevent>
      <img v-for="(s, i) in slides" :key="s.src" :src="asset(s.src)" :alt="s.alt || s.label"
        :loading="i === 0 ? 'eager' : 'lazy'" decoding="async"
        class="absolute inset-0 w-full h-full transition-opacity duration-700"
        :class="i === current ? 'opacity-100' : 'opacity-0'" />
      <button type="button" aria-label="Image précédente" class="flex absolute top-1/2 -translate-y-1/2 -left-12 z-10 w-8 h-8 md:w-9 md:h-9 items-center justify-center rounded-full bg-white/80 text-brand-dark shadow ring-1 ring-black/10 backdrop-blur opacity-80 md:opacity-0 md:group-hover/car:opacity-100 focus-visible:opacity-100 hover:bg-white transition" @click="prev"><svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M15 5l-7 7 7 7"/></svg></button>
        <button type="button" aria-label="Image suivante" class="flex absolute top-1/2 -translate-y-1/2 -right-12 z-10 w-8 h-8 md:w-9 md:h-9 items-center justify-center rounded-full bg-white/80 text-brand-dark shadow ring-1 ring-black/10 backdrop-blur opacity-80 md:opacity-0 md:group-hover/car:opacity-100 focus-visible:opacity-100 hover:bg-white transition" @click="next"><svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M9 5l7 7-7 7"/></svg></button>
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
let startX = null
function down(e) { if (e.target.closest('button')) return; startX = e.clientX; e.currentTarget.setPointerCapture?.(e.pointerId) }
function up(e) {
  if (startX === null) return
  const dx = e.clientX - startX; startX = null
  if (Math.abs(dx) > 40) (dx < 0 ? next() : prev())
}
function prev() { current.value = (current.value - 1 + props.slides.length) % props.slides.length }
function next() { current.value = (current.value + 1) % props.slides.length }
onMounted(() => {
  const reduce = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches
  if (reduce) return
  timer = setInterval(() => { if (!paused.value) current.value = (current.value + 1) % props.slides.length }, props.interval)
})
onBeforeUnmount(() => { if (timer) clearInterval(timer) })
</script>
