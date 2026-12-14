<template>
  <div>
    <PageHero eyebrow="PyrOLD.fr — notre plateforme" idx="03" fullscreen
      title="Piloter les obligations de débroussaillement de votre territoire, parcelle par parcelle"
      intro="L'application de gestion et de pilotage des OLD, de la parcelle à l'échelle intercommunale. Notre cartographie suit la méthode la plus conforme aux textes réglementaires.">
      <!-- Relief (courbes de niveau) en fond à droite, estompé vers la gauche -->
      <template #bg>
        <img :src="asset('/img/courbes-niveau.webp')" alt="" aria-hidden="true"
          class="hero-contours hidden md:block pointer-events-none select-none absolute inset-y-0 right-0 z-0 h-full w-[52%] object-cover object-right" />
      </template>
      <!-- Cône de propagation du feu sur relief (animation) -->
      <template #visual>
        <div class="relative aspect-square max-w-[420px] ml-auto"><HeroFireMap /></div>
      </template>
      <template #cta>
        <a href="https://pyrold.fr" target="_blank" rel="noopener" class="btn btn-primary inline-flex items-center gap-2">
          Accéder à PyrOLD
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M7 17L17 7M17 7H9m8 0v8"/></svg>
        </a>
      </template>
    </PageHero>

    <!-- Le problème : chaîne réglementaire interactive + obstacles (section fusionnée) -->
    <ChaineReglementaire />

    <!-- Enjeux pris en compte et équidistances réelles -->
    <EnjeuxEquidistance />

    <!-- La réponse : présentation interactive des modules -->
    <PyroldModules />

    <!-- Sécurité (compacte) -->
    <section class="py-8 sm:py-10 bg-brand-cream border-y border-brand-dark/10">
      <div class="container-x" v-reveal>
        <div class="flex flex-wrap items-baseline gap-x-4 gap-y-1 mb-5">
          <h2 class="font-display font-bold text-xl text-brand-dark">Vos données protégées</h2>
          <p class="eyebrow">— Sécurité &amp; conformité</p>
        </div>
        <ul class="grid grid-cols-2 lg:grid-cols-4 gap-px bg-brand-dark/10 border border-brand-dark/10">
          <li v-for="x in security" :key="x" class="bg-white px-5 py-4 flex items-center gap-3 text-sm text-brand-dark leading-snug">
            <svg class="w-5 h-5 text-brand-forest flex-none" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/></svg>{{ x }}
          </li>
        </ul>
      </div>
    </section>

    <!-- Résumé : comparatif gratuit / payant / PyrOLD -->
    <ComparatifGratuit />

    <!-- Témoignage -->
    <section class="section bg-brand-dark">
      <figure class="container-x max-w-3xl" v-reveal>
        <svg class="w-10 h-10 text-brand-orange mb-6" fill="currentColor" viewBox="0 0 24 24"><path d="M7.17 6A5.17 5.17 0 0 0 2 11.17V18h6.83v-6.83H5.5A2.67 2.67 0 0 1 8.17 8.5V6zm11 0A5.17 5.17 0 0 0 13 11.17V18h6.83v-6.83H16.5a2.67 2.67 0 0 1 2.67-2.67V6z"/></svg>
        <blockquote class="font-display font-semibold text-2xl sm:text-3xl leading-snug text-white">« PLACEHOLDER — témoignage d'une commune utilisatrice de PyrOLD, à intégrer. »</blockquote>
        <figcaption class="mt-6 text-sm text-white/70">Maire de [commune] — [département]</figcaption>
      </figure>
    </section>

    <CtaBand title="Voir PyrOLD sur vos données" text="Une démonstration de 30 minutes, sur vos données réelles, gratuite et sans engagement." cta="Demander une démonstration" />
  </div>
</template>

<script setup>
const security = [
  'Hébergement en France et en Union européenne',
  'Sauvegardes sécurisées quotidiennes',
  'Conforme au RGPD',
  'Accès par rôles (agents, élus, citoyens)',
]
</script>

<style scoped>
/* Relief de fond du hero : courbes de niveau réelles, cantonnées à droite, estompées vers la gauche */
.hero-contours {
  opacity: .4;
  -webkit-mask-image: linear-gradient(to right, transparent 0%, #000 42%);
  mask-image: linear-gradient(to right, transparent 0%, #000 42%);
  transform: translateZ(0);
  will-change: transform;
}
</style>
