<template>
  <div class="relative group/car" @mouseenter="paused = true" @mouseleave="paused = false">
    <!-- Fenêtre navigateur : carrousel des vues desktop -->
    <div class="rounded-lg overflow-hidden border border-brand-dark/15 shadow-2xl bg-white">
      <div class="h-9 bg-brand-dark flex items-center gap-1.5 px-4">
        <span class="w-2.5 h-2.5 rounded-full bg-white/25"></span>
        <span class="w-2.5 h-2.5 rounded-full bg-white/25"></span>
        <span class="w-2.5 h-2.5 rounded-full bg-white/25"></span>
        <span class="ml-3 font-mono text-[10px] text-white/40">pyrold.fr</span>
      </div>
      <div class="relative aspect-[1536/783] bg-brand-cream select-none cursor-grab active:cursor-grabbing touch-pan-y" @pointerdown="down" @pointerup="up" @pointercancel="startX = null" @dragstart.prevent>
        <img v-for="(s, i) in slides" :key="s.src" :src="asset(s.src)" :alt="s.alt"
          loading="lazy" decoding="async"
          class="absolute inset-0 w-full h-full object-cover transition-opacity duration-700"
          :class="i === current ? 'opacity-100' : 'opacity-0'" />
        <!-- Légende de la vue courante -->
        <div class="absolute bottom-0 inset-x-0 p-3 bg-gradient-to-t from-brand-dark/70 to-transparent">
          <p class="font-mono text-[11px] uppercase tracking-wider text-white">{{ slides[current].label }}</p>
        </div>
      </div>
    </div>

    <!-- Mockup mobile incrusté (le cadre du téléphone est déjà dans l'image) -->
    <!-- Le téléphone défile en même temps que le navigateur (même index : vue mobile associée à chaque vue PC) -->
    <div class="absolute -bottom-8 -right-1 sm:-right-3 w-28 sm:w-32 drop-shadow-2xl pointer-events-none">
      <div class="relative" style="aspect-ratio:700/1506">
        <img v-for="(s, i) in slides" :key="s.mobile" :src="asset(s.mobile)" :alt="i === current ? s.mobileAlt : ''" :aria-hidden="i !== current"
          loading="lazy" decoding="async" class="absolute inset-0 w-full h-full block transition-opacity duration-700"
          :class="i === current ? 'opacity-100' : 'opacity-0'" />
      </div>
    </div>

    <!-- Contrôles : puces -->
    <div class="mt-7 flex items-center gap-2.5">
      <button v-for="(s, i) in slides" :key="'dot' + i" type="button" @click="go(i)"
        :aria-label="'Voir : ' + s.label" :aria-current="i === current"
        class="h-2 rounded-full transition-all"
        :class="i === current ? 'w-6 bg-brand-orange' : 'w-2 bg-brand-dark/20 hover:bg-brand-dark/40'"></button>
      <div class="ml-3 flex items-center gap-2">
        <button type="button" aria-label="Image précédente" class="inline-flex w-8 h-8 items-center justify-center rounded-full border border-brand-dark/20 text-brand-dark/70 hover:text-brand-orange hover:border-brand-orange transition" @click="prev"><svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M15 5l-7 7 7 7"/></svg></button>
        <button type="button" aria-label="Image suivante" class="inline-flex w-8 h-8 items-center justify-center rounded-full border border-brand-dark/20 text-brand-dark/70 hover:text-brand-orange hover:border-brand-orange transition" @click="next"><svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M9 5l7 7-7 7"/></svg></button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

// Vues du produit (captures Cuers démo) — ordre défini par l'utilisateur.
const slides = [
  { src: '/img/pyrold-showcase-1.webp', mobile: '/img/pyrold-showcase-mobile-cadre.webp', mobileAlt: 'La carte des OLD sur smartphone', label: 'Cartographie des OLD & suivi de terrain', alt: 'PyrOLD — carte des OLD communales de Cuers' },
  { src: '/img/pyrold-showcase-2.webp', mobile: '/img/pyrold-terrain-parcelle-infos.webp', mobileAlt: 'PyrOLD sur smartphone : informations et suivi d’une parcelle', label: 'Fiche parcelle : obligations & surfaces', alt: 'PyrOLD — fiche d’une parcelle génératrice' },
  { src: '/img/pyrold-showcase-3.webp', mobile: '/img/pyrold-terrain-parcelle-carte.webp', mobileAlt: 'PyrOLD sur smartphone : zonage OLD d’une parcelle sur la carte', label: 'Répartition & suivi du débroussaillement', alt: 'PyrOLD — répartition des surfaces et suivi du débroussaillement' },
  { src: '/img/pyrold-showcase-4.webp', mobile: '/img/pyrold-terrain-outils.webp', mobileAlt: 'PyrOLD sur smartphone : outils de mesure et note géolocalisée', label: 'Tableau de bord communal', alt: 'PyrOLD — tableau de bord et statistiques communales' },
  { src: '/img/pyrold-showcase-5.webp', mobile: '/img/pyrold-terrain-photo.webp', mobileAlt: 'PyrOLD sur smartphone : photo terrain géolocalisée', label: 'Suivi des courriers (LRAR, préfet)', alt: 'PyrOLD — suivi et génération des courriers' },
]

const current = ref(0)
const paused = ref(false)
let timer = null

function go(i) { current.value = i }
function next() { current.value = (current.value + 1) % slides.length }
function prev() { current.value = (current.value - 1 + slides.length) % slides.length }
// Glisser à la souris ou au doigt
let startX = null
function down(e) { if (e.target.closest('button')) return; startX = e.clientX; e.currentTarget.setPointerCapture?.(e.pointerId) }
function up(e) {
  if (startX === null) return
  const dx = e.clientX - startX; startX = null
  if (Math.abs(dx) > 40) (dx < 0 ? next() : prev())
}

onMounted(() => {
  const reduce = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches
  if (reduce) return
  timer = setInterval(() => { if (!paused.value) next() }, 4500)
})
onBeforeUnmount(() => { if (timer) clearInterval(timer) })
</script>
