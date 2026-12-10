<template>
  <!-- Chaîne réglementaire des OLD : du Code forestier à l'obligation sur le terrain.
       Interactive : survol / clic / clavier sur une étape → son détail s'affiche dessous. -->
  <section class="section bg-white border-b border-brand-dark/10">
    <div class="container-x">
      <div v-reveal class="max-w-3xl mb-10">
        <p class="eyebrow mb-3">— Le problème</p>
        <h2 class="h-section">Un zonage OLD conforme, c'est plus compliqué qu'il n'y paraît</h2>
        <p class="mt-5 text-brand-mid leading-relaxed">Du principe général à l'obligation sur le terrain, la règle passe par plusieurs niveaux, et chacun en modifie le calcul.</p>
      </div>

      <div v-reveal="80">
        <div class="flex flex-col lg:flex-row lg:items-stretch gap-3 lg:gap-0" role="tablist" aria-label="Chaîne réglementaire des OLD">
          <template v-for="(e, i) in etapes" :key="e.id">
            <button type="button" role="tab" :aria-selected="actif === i" :id="'chaine-' + e.id"
              class="etape relative flex-1 rounded-2xl px-5 py-6 text-center transition duration-200 outline-none focus-visible:ring-4 focus-visible:ring-brand-orange/40"
              :class="[e.cls, actif === i ? 'is-actif' : 'is-inactif']"
              @mouseenter="actif = i" @focus="actif = i" @click="actif = i">
              <span v-if="e.optionnel" class="block text-[11px] italic leading-tight mb-1.5 opacity-90">{{ e.optionnel }}</span>
              <span class="block font-display font-extrabold uppercase leading-[1.1] text-lg sm:text-xl">{{ e.titre }}</span>
              <span class="block mt-2 text-sm leading-snug opacity-95">{{ e.sous }}</span>
              <template v-if="e.titre2">
                <span class="block my-3 h-px bg-brand-orange/40"></span>
                <span class="block font-display font-extrabold uppercase text-base">{{ e.titre2 }}</span>
                <span class="block mt-1 text-sm leading-snug opacity-95">{{ e.sous2 }}</span>
              </template>
            </button>
            <!-- flèche -->
            <div v-if="i < etapes.length - 1" class="flex-none flex items-center justify-center lg:w-12 text-brand-dark/45" aria-hidden="true">
              <svg class="w-7 h-7 rotate-90 lg:rotate-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
                <path d="M3 12h16M13 6l6 6-6 6" />
              </svg>
            </div>
          </template>
        </div>

        <!-- Détail de l'étape active -->
        <div class="mt-6 border-l-4 px-6 py-5 bg-brand-cream min-h-[8.5rem]" :style="{ borderColor: etapes[actif].couleur }" role="tabpanel" :aria-labelledby="'chaine-' + etapes[actif].id" aria-live="polite">
          <p class="font-mono text-[11px] uppercase tracking-wider text-brand-mid">Étape {{ actif + 1 }} sur {{ etapes.length }}</p>
          <p class="mt-1 font-display font-bold text-lg text-brand-dark">{{ etapes[actif].detailTitre }}</p>
          <p v-if="etapes[actif].stat" class="mt-3 inline-block rounded bg-brand-orange px-3 py-1.5 font-display font-bold text-white">{{ etapes[actif].stat }}</p>
          <ul class="mt-3 space-y-2">
            <li v-for="d in etapes[actif].details" :key="d" class="flex items-start gap-3 text-brand-dark leading-relaxed">
              <span class="mt-2 w-1.5 h-1.5 rounded-full flex-none" :style="{ background: etapes[actif].couleur }"></span>{{ d }}
            </li>
          </ul>
        </div>
        <p class="mt-4 text-center italic text-brand-mid text-sm">Du principe général à l'obligation sur le terrain : la chaîne réglementaire.</p>
      </div>

      <p class="mt-10 text-xl leading-relaxed text-brand-dark font-display font-medium max-w-3xl" v-reveal>
        Résultat pour les communes, EPCI, SDIS et propriétaires fonciers : une information dispersée, difficile à opérationnaliser sur le terrain.
      </p>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const actif = ref(0)

const etapes = [
  {
    id: 'code', cls: 'bg-brand-dark text-white', couleur: '#1B2A3B',
    titre: 'Code forestier', sous: 'art. L131-1 et suivants',
    detailTitre: 'Le cadre général : un principe national',
    details: [
      'Pose l\'obligation de débroussailler et désigne qui en est responsable (art. L134-8) : le propriétaire de l\'installation ou du terrain, selon les cas.',
      'Règle les situations où plusieurs obligés se superposent sur une même parcelle (art. L131-13) et prévoit les sanctions (art. L134-9).',
      'Depuis la loi du 10 juillet 2023, le contrôle relève du maire : informer, contrôler, mettre en demeure.',
    ],
  },
  {
    id: 'prefectoral', cls: 'bg-brand-orange text-white', couleur: '#E8651A',
    titre: 'Arrêté préfectoral', sous: 'modalités par département',
    detailTitre: 'Chaque préfecture fixe ses propres modalités',
    stat: '48 arrêtés préfectoraux pour 52 départements soumis aux OLD',
    details: [
      'Distances de débroussaillement, zones concernées, cas particuliers : ils changent d\'un département à l\'autre.',
      'C\'est ce niveau qui rend le calcul du zonage complexe : il faut paramétrer chaque arrêté en vigueur.',
    ],
  },
  {
    id: 'local', cls: 'bg-[#FDEBDD] text-brand-orange border-[3px] border-brand-orange', couleur: '#E8651A',
    optionnel: 'selon la commune (optionnel)',
    titre: 'Arrêté municipal', sous: 'le maire précise l\'application',
    titre2: 'PPRIF', sous2: 'règles renforcées (préfet)',
    detailTitre: 'Deux niveaux locaux qui peuvent durcir ou préciser les règles',
    details: [
      'L\'arrêté municipal, lorsqu\'il existe, précise l\'application de l\'arrêté préfectoral sur la commune.',
      'Dans un PPRIF (plan de prévention des risques d\'incendie de forêt), les règles sont renforcées : la distance de débroussaillement peut passer de 50 à 100 m, et les travaux prescrits par le plan sont à la charge du propriétaire de la construction ou de l\'installation.',
    ],
  },
  {
    id: 'terrain', cls: 'bg-[#16a34a] text-white', couleur: '#16a34a',
    titre: 'OLD sur le terrain', sous: 'débroussaillement obligatoire',
    detailTitre: 'Une obligation concrète, parcelle par parcelle',
    details: [
      'Au bout de la chaîne : une surface précise à débroussailler, sur une parcelle précise, par un obligé identifié.',
      'C\'est ce que PyrOLD calcule, cartographie et pilote : zonage, courriers, contrôles et suivi des travaux.',
    ],
  },
]
</script>

<style scoped>
.etape { box-shadow: 0 1px 0 rgba(27, 42, 59, .06); }
.is-inactif { opacity: .72; transform: scale(.985); }
.is-actif { opacity: 1; transform: translateY(-3px); box-shadow: 0 14px 28px -12px rgba(27, 42, 59, .45); }
@media (prefers-reduced-motion: reduce) { .is-actif, .is-inactif { transform: none; } }
</style>
