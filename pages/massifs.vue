<template>
  <div>
    <PageHero eyebrow="Accès aux massifs forestiers" idx="MF"
      title="Quels massifs sont ouverts aujourd'hui ?"
      intro="Les niveaux de danger et les restrictions d'accès des massifs de 15 départements, publiés chaque jour par les préfectures, réunis sur une seule carte.">
      <template #cta>
        <a href="#carte" class="btn btn-primary">Voir la carte du jour</a>
        <a href="https://pyrold.fr/cuers_demo/carte" target="_blank" rel="noopener" class="btn btn-ghost">Découvrir PyrOLD ↗</a>
      </template>
    </PageHero>

    <!-- Chiffres -->
    <section class="border-b border-brand-dark/10 bg-white">
      <div class="container-x grid grid-cols-2 md:grid-cols-4 divide-x divide-brand-dark/10">
        <div v-for="c in chiffres" :key="c.l" class="py-7 px-5 first:pl-0">
          <p class="font-display font-extrabold text-3xl text-brand-dark">{{ c.v }}</p>
          <p class="mt-1 text-sm text-brand-mid leading-snug">{{ c.l }}</p>
        </div>
      </div>
    </section>

    <!-- Carte -->
    <section id="carte" class="section scroll-mt-24">
      <div class="container-x">
        <div v-reveal class="max-w-2xl mb-8">
          <p class="eyebrow mb-3">— La carte du jour</p>
          <h2 class="h-section">Survolez un massif, cliquez pour le détail</h2>
          <p class="mt-4 text-brand-mid leading-relaxed">Choisissez aujourd'hui ou demain, ouvrez un département pour zoomer sur ses massifs et lire son échelle de niveaux.</p>
        </div>
        <ClientOnly>
          <MassifsCarte />
          <template #fallback>
            <div class="h-[520px] lg:h-[680px] rounded-xl bg-brand-dark/90 flex items-center justify-center font-mono text-xs text-white/60">chargement de la carte…</div>
          </template>
        </ClientOnly>
        <p class="mt-4 text-sm text-brand-mid leading-relaxed max-w-4xl">
          Chaque département applique sa propre échelle (3 à 6 niveaux, définie par arrêté préfectoral) : les couleurs reproduites ici sont celles des cartes officielles de chaque département.
          Cliquez sur un massif ou un département pour le détail et le lien officiel. <strong class="text-brand-dark">Vérifiez toujours la carte officielle avant toute sortie ou chantier.</strong>
        </p>
      </div>
    </section>

    <!-- Comment lire -->
    <section class="section bg-brand-cream border-y border-brand-dark/10">
      <div class="container-x">
        <SectionHeader eyebrow="Bien utiliser la carte" title="Trois choses à savoir" />
        <div class="grid md:grid-cols-3 gap-px bg-brand-dark/10 border border-brand-dark/10">
          <div v-for="(p, i) in reperes" :key="p.t" v-reveal="i * 70" class="bg-white p-8">
            <span class="idx">{{ String(i + 1).padStart(2, '0') }}</span>
            <h3 class="mt-3 font-display font-bold text-brand-dark">{{ p.t }}</h3>
            <p class="mt-2 text-brand-mid leading-relaxed">{{ p.d }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Passerelle PyrOLD -->
    <section class="section">
      <div class="container-x grid lg:grid-cols-12 gap-10 items-center bg-brand-dark text-white rounded-lg p-8 sm:p-12" v-reveal>
        <div class="lg:col-span-8">
          <p class="font-mono text-[11px] uppercase tracking-wider text-brand-orange-bright mb-3">— Se protéger du feu commence chez soi</p>
          <h2 class="font-display font-extrabold text-2xl sm:text-3xl leading-tight">Le débroussaillement est une obligation légale, et la protection la plus efficace des personnes et des biens</h2>
          <p class="mt-4 text-white/80 leading-relaxed">PyrOLD rend la loi lisible et applicable pour les collectivités : visualiser les périmètres OLD parcelle par parcelle, suivre leur réalisation et piloter les campagnes de contrôle.</p>
        </div>
        <div class="lg:col-span-4 flex lg:justify-end">
          <NuxtLink to="/pyrold" class="btn btn-primary">Découvrir PyrOLD</NuxtLink>
        </div>
      </div>
    </section>

    <CtaBand title="Une question sur les massifs ou les OLD ?" text="Nos ingénieurs vous répondent : cartographie des OLD, aléa feu de forêt, appui aux collectivités." cta="Nous contacter" />
  </div>
</template>

<script setup>
const chiffres = [
  { v: '179', l: 'massifs cartographiés' },
  { v: '15', l: 'départements couverts' },
  { v: '2', l: 'jours : aujourd\'hui et demain' },
  { v: '3 à 6', l: 'niveaux selon l\'arrêté de chaque département' },
]
const reperes = [
  { t: 'Une échelle par département', d: 'Chaque préfecture définit ses niveaux et leurs conséquences. Un niveau 3 en Drôme n\'a pas la même portée qu\'un niveau 3 dans le Var : lisez la légende du département.' },
  { t: 'Une publication quotidienne', d: 'Les cartes du lendemain sont généralement publiées en fin d\'après-midi, vers 18 h. Un département « non publié » n\'a pas encore diffusé sa carte.' },
  { t: 'La carte officielle fait foi', d: 'Les périmètres affichés sont simplifiés pour la lecture. Pour une sortie ou un chantier, consultez la carte officielle du département via le lien dans chaque fiche.' },
]
</script>
