<template>
  <div class="relative group/car" @mouseenter="paused = true" @mouseleave="paused = false">
    <div class="rounded-lg overflow-hidden border border-brand-dark/15 shadow-2xl bg-white">
      <div class="h-9 bg-brand-dark flex items-center gap-1.5 px-4">
        <span class="w-2.5 h-2.5 rounded-full bg-white/25"></span>
        <span class="w-2.5 h-2.5 rounded-full bg-white/25"></span>
        <span class="w-2.5 h-2.5 rounded-full bg-white/25"></span>
        <span class="ml-3 font-mono text-[10px] text-white/40">pyrold.fr</span>
      </div>
      <!-- Titre de l'écran : au-dessus de l'image, en texte foncé lisible -->
      <div class="min-h-[2.75rem] flex items-center px-4 py-2 bg-white border-b border-brand-dark/10">
        <p class="font-mono text-[11px] sm:text-xs font-semibold uppercase tracking-wider text-brand-dark leading-snug">{{ slides[current].label }}</p>
      </div>
      <div class="relative bg-brand-cream select-none cursor-grab active:cursor-grabbing touch-pan-y" :class="aspect" @pointerdown="down" @pointerup="up" @pointercancel="startX = null" @dragstart.prevent>
        <img v-for="(s, i) in slides" :key="s.src" :src="asset(s.src)" :alt="s.alt || s.label"
          loading="lazy" decoding="async"
          class="absolute inset-0 w-full h-full transition-opacity duration-700"
          :class="[i === current ? 'opacity-100' : 'opacity-0', contain ? 'object-contain' : 'object-cover']" />
      </div>
    </div>

    <div class="mt-6 flex items-center gap-2.5">
      <button v-for="(s, i) in slides" :key="'d' + i" type="button" @click="current = i"
        :aria-label="'Voir : ' + s.label" :aria-current="i === current"
        class="h-2 rounded-full transition-all"
        :class="i === current ? 'w-6 bg-brand-orange' : 'w-2 bg-brand-dark/20 hover:bg-brand-dark/40'"></button>
      <div class="ml-auto flex items-center gap-2">
        <button type="button" aria-label="Image précédente" class="inline-flex w-8 h-8 items-center justify-center rounded-full border border-brand-dark/20 text-brand-dark/70 hover:text-brand-orange hover:border-brand-orange transition" @click="prev"><svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M15 5l-7 7 7 7"/></svg></button>
        <button type="button" aria-label="Image suivante" class="inline-flex w-8 h-8 items-center justify-center rounded-full border border-brand-dark/20 text-brand-dark/70 hover:text-brand-orange hover:border-brand-orange transition" @click="next"><svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M9 5l7 7-7 7"/></svg></button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const props = defineProps({
  slides: { type: Array, required: true },
  contain: { type: Boolean, default: false },
  interval: { type: Number, default: 5000 },
  aspect: { type: String, default: 'aspect-[16/10]' },
})

const current = ref(0)
const paused = ref(false)
let startX = null
function down(e) { if (e.target.closest('button')) return; startX = e.clientX; e.currentTarget.setPointerCapture?.(e.pointerId) }
function up(e) {
  if (startX === null) return
  const dx = e.clientX - startX; startX = null
  if (Math.abs(dx) > 40) (dx < 0 ? next() : prev())
}
function prev() { current.value = (current.value - 1 + props.slides.length) % props.slides.length }
function next() { current.value = (current.value + 1) % props.slides.length }
let timer = null

onMounted(() => {
  const reduce = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches
  if (reduce) return
  timer = setInterval(() => { if (!paused.value) current.value = (current.value + 1) % props.slides.length }, props.interval)
})
onBeforeUnmount(() => { if (timer) clearInterval(timer) })
</script>
