<template>
  <!-- Récapitulatif : ce que PyrOLD fait et que le gratuit ne fait pas (interactif) -->
  <section class="section">
    <div class="container-x">
      <div v-reveal class="max-w-3xl mb-6 sm:mb-10">
        <p class="eyebrow mb-3">— En résumé</p>
        <h2 class="h-section">Ce que PyrOLD fait, <span class="text-brand-orange-deep">et que le gratuit ne fait pas</span></h2>
        <p class="mt-5 text-brand-mid leading-relaxed">
          Les « cartes gratuites » montrent uniquement où débroussailler à partir du bâti cadastré et des zonages d'urbanisme, à titre indicatif.
          Voici l'essentiel de ce que PyrOLD fait en plus.
        </p>
      </div>

      <div v-reveal="80">
        <!-- Filtres par thème -->
        <div class="flex flex-wrap gap-2 mb-5" role="tablist" aria-label="Filtrer par thème">
          <button type="button" role="tab" :aria-selected="filtre === -1" class="chip" :class="filtre === -1 && 'chip-on'" @click="filtre = -1">Tout</button>
          <button v-for="(g, i) in groupes" :key="g.titre" type="button" role="tab" :aria-selected="filtre === i" class="chip" :class="filtre === i && 'chip-on'" @click="filtre = i">{{ g.titre.replace(/^\d\.\s/, '') }}</button>
        </div>


        <div class="border border-brand-dark/10 bg-white overflow-x-auto">
          <table class="w-full sm:min-w-[34rem] text-left">
            <thead>
              <tr class="border-b border-brand-dark/10">
                <th class="py-3 pl-3 sm:pl-5 pr-2 sm:pr-3 font-mono text-[10px] sm:text-[11px] uppercase tracking-wider text-brand-mid font-normal">Fonction</th>
                <th v-for="c in colonnes" :key="c.id" class="w-[4.2rem] sm:w-24 py-3 px-1 sm:px-2 text-center align-bottom">
                  <span class="block font-display font-bold text-sm" :class="c.id === 2 ? 'text-white bg-brand-forest rounded px-2 py-1.5' : 'text-brand-dark'">{{ c.nom }}</span>
                  <span v-if="c.sous" class="hidden sm:block mt-1 font-mono text-[10px] text-brand-mid leading-tight">{{ c.sous }}</span>
                </th>
              </tr>
            </thead>
            <tbody>
              <template v-for="(g, gi) in visibles" :key="g.titre">
                <tr><th colspan="4" class="pt-5 pb-2 pl-3 sm:pl-5 font-display font-bold text-brand-forest-deep">{{ g.titre }}</th></tr>
                <tr v-for="l in g.lignes" :key="l.t" class="border-t border-brand-dark/5 cursor-default transition-colors hover:bg-brand-orange/5" @mouseenter="survol = l.t" @mouseleave="survol = ''">
                  <td class="py-2.5 pl-3 sm:pl-5 pr-2 sm:pr-3 text-[13px] sm:text-sm text-brand-dark leading-snug">{{ l.t }}</td>
                  <td v-for="(v, k) in l.v" :key="k" class="text-center" :class="k === 2 && 'bg-brand-forest/10'">
                    <span class="inline-block text-lg font-bold" :class="marque[v].cls" :title="marque[v].titre">{{ marque[v].s }}</span>
                  </td>
                </tr>
              </template>
            </tbody>
            <tfoot>
              <tr class="border-t-2 border-brand-dark/15">
                <th class="py-3 pl-5 pr-3 font-display font-bold text-sm text-brand-dark">Fonctions couvertes <span class="font-normal text-brand-mid">({{ total }} dans cette vue)</span></th>
                <td v-for="(s, k) in scores" :key="k" class="text-center font-mono text-sm font-bold" :class="k === 2 ? 'bg-brand-forest/10 text-brand-forest-deep' : 'text-brand-dark'">{{ s }} / {{ total }}</td>
              </tr>
            </tfoot>
          </table>
        </div>
        <p class="mt-3 text-sm text-brand-mid"><span class="text-brand-forest-deep font-bold">✓</span> oui · <span class="text-[#d49a00] font-bold">✓</span> partiel · <span class="text-red-600 font-bold">✗</span> non</p>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'

const filtre = ref(-1)
const survol = ref('')

const colonnes = [
  { id: 0, nom: 'Gratuit' },
  { id: 1, nom: 'Payant', sous: 'simples cartes' },
  { id: 2, nom: 'PyrOLD' },
]
// 0 = non, 1 = oui, 2 = partiel — ordre : [gratuit, payant simples cartes, PyrOLD]
const marque = {
  0: { s: '✗', cls: 'text-red-600', titre: 'Non' },
  1: { s: '✓', cls: 'text-brand-forest-deep', titre: 'Oui' },
  2: { s: '✓', cls: 'text-[#d49a00]', titre: 'Partiel' },
}
const groupes = [
  { titre: '1. Les courriers et la procédure', lignes: [
    { t: 'Courriers générés et émis en un clic, au nom/adresse des voisins', v: [0, 0, 1] },
    { t: 'Suivi de la procédure, alertes de délai et relances', v: [0, 0, 1] },
    { t: 'Avis de travaux en série pour les gestionnaires de routes', v: [0, 0, 1] },
  ] },
  { titre: '2. Le contrôle et le terrain', lignes: [
    { t: 'Pré-diagnostic par satellite, parcelle par parcelle', v: [0, 0, 1] },
    { t: 'Contrôles priorisés et suivis, statut par statut', v: [0, 0, 1] },
    { t: 'Géolocalisation, photos et notes sur smartphone, même sans réseau', v: [0, 0, 1] },
    { t: 'Relevés partagés en temps réel entre les agents', v: [0, 0, 1] },
    { t: 'Routes suivies rive droite et rive gauche, par strate', v: [0, 0, 1] },
  ] },
  { titre: '3. Ce que la commune obtient', lignes: [
    { t: 'Tableaux de bord de pilotage et de contrôle', v: [0, 0, 1] },
    { t: 'Fiche PDF par parcelle : carte et données par parcelle impactée', v: [0, 1, 1] },
    { t: 'Les seules OLD de la commune, affichées en un clic', v: [0, 0, 1] },
    { t: 'Mode citoyen : chaque habitant télécharge le plan OLD de ses parcelles', v: [0, 0, 1] },
    { t: 'Vision d\'ensemble pour l\'intercommunalité', v: [0, 0, 1] },
  ] },
  { titre: '4. Ce qui génère une OLD', lignes: [
    { t: 'Routes, autoroutes, voies ferrées et pistes DFCI', v: [0, 1, 1] },
    { t: 'Lignes électriques BT, HTA, HTB et voies d\'accès privées', v: [0, 0, 1] },
    { t: 'Installations classées (ICPE, SEVESO), antennes et pylônes', v: [0, 2, 1] },
    { t: 'Piscines, caravanes, campings, citernes, décharges, dépôts, serres…', v: [0, 2, 1] },
  ] },
  { titre: '5. Les règles de calcul (variables selon les communes)', lignes: [
    { t: 'Bande attribuée au gestionnaire de la route ou du réseau', v: [0, 2, 1] },
    { t: 'Zonages PPRIF (jusqu\'à 200 m) et arrêtés municipaux appliqués', v: [0, 1, 1] },
    { t: 'Calcul à la parcelle, conformément au code forestier', v: [0, 0, 1] },
  ] },
  { titre: '6. Le service', lignes: [
    { t: 'Trace datée de chaque action, utile en cas de contentieux', v: [0, 0, 1] },
    { t: 'Rien à installer : ordinateur, tablette ou smartphone', v: [0, 0, 1] },
    { t: 'Propriétaires mis à jour chaque année (mutations foncières)', v: [0, 0, 1] },
  ] },
]

const visibles = computed(() =>
  groupes
    .filter((_, i) => filtre.value === -1 || filtre.value === i)
        .filter(g => g.lignes.length)
)
const toutes = computed(() => visibles.value.flatMap(g => g.lignes))
const total = computed(() => toutes.value.length)
// Une fonction partielle compte pour une demi-fonction
const scores = computed(() => [0, 1, 2].map(k => {
  const n = toutes.value.reduce((a, l) => a + (l.v[k] === 1 ? 1 : l.v[k] === 2 ? 0.5 : 0), 0)
  return Number.isInteger(n) ? n : n.toFixed(1).replace('.', ',')
}))
</script>

<style scoped>
.chip { padding: .4rem .85rem; border: 1px solid rgba(27,42,59,.18); border-radius: 999px; font-size: .8rem; color: #1B2A3B; background: #fff; transition: all .15s; }
.chip:hover { border-color: #E8651A; }
.chip-on { background: #1B2A3B; color: #fff; border-color: #1B2A3B; }
</style>
