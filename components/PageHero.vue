<template>
  <section class="relative bg-brand-cream border-b border-brand-dark/10 overflow-hidden"
    :class="fullscreen ? 'md:flex md:items-center md:min-h-[calc(100svh-81px)] lg:min-h-[calc(100svh-97px)]' : ''">
    <!-- Fond optionnel (ex. courbes de niveau), derrière le contenu -->
    <slot name="bg" />
    <div class="relative z-10 container-x w-full pt-10 pb-10 sm:pt-24 sm:pb-20 grid lg:grid-cols-12 gap-8 items-end">
      <div class="lg:col-span-8" v-reveal>
        <p class="eyebrow mb-4 sm:mb-5">{{ eyebrow }}</p>
        <h1 class="font-display font-extrabold text-[1.85rem] sm:text-5xl lg:text-6xl leading-[1.1] sm:leading-[1.05] tracking-tight text-brand-dark break-words">{{ title }}</h1>
        <p v-if="intro" class="mt-4 sm:mt-6 text-base sm:text-lg text-brand-mid max-w-2xl leading-relaxed">{{ intro }}</p>
        <div v-if="$slots.cta" class="mt-6 sm:mt-8 flex flex-wrap gap-3">
          <slot name="cta" />
        </div>
      </div>
      <div v-if="$slots.visual" class="lg:col-span-4 hidden lg:block">
        <slot name="visual" />
      </div>
      <div v-else-if="idx" class="lg:col-span-4 hidden lg:flex justify-end">
        <span class="font-mono font-extrabold leading-none text-brand-orange/15" style="font-size:9rem">{{ idx }}</span>
      </div>
    </div>
  </section>
</template>

<script setup>
// fullscreen : sur tablette et PC, le hero remplit l'écran sous l'en-tête
const props = defineProps({ eyebrow: String, title: String, intro: String, idx: String, fullscreen: Boolean })

// Métadonnées par page dérivées du titre + intro (déjà fournis par chaque page).
// La description/OG tombe sur les défauts de nuxt.config si l'intro est absente.
useSeoMeta({
  title: `${props.title} — PyroVigil`,
  ogTitle: `${props.title} — PyroVigil`,
  description: props.intro,
  ogDescription: props.intro,
})
</script>
