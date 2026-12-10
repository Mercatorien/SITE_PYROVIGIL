<template>
  <section class="section">
    <div class="container-x">
      <!-- Enjeux pris en compte -->
      <div class="grid lg:grid-cols-12 gap-10 lg:gap-14">
        <div class="lg:col-span-4" v-reveal>
          <p class="eyebrow mb-3">— Les enjeux pris en compte</p>
          <h2 class="h-section">Quels enjeux génèrent une OLD ?</h2>
          <p class="mt-5 text-brand-mid leading-relaxed">
            Deux familles d'enjeux, dont les <span class="text-brand-dark font-semibold">distances</span> sont fixées par l'arrêté préfectoral.
            PyrOLD les prend toutes en compte dans le calcul du zonage.
          </p>
        </div>

        <div class="lg:col-span-8 grid sm:grid-cols-2 gap-px bg-brand-dark/10 border border-brand-dark/10" v-reveal="80">
          <div v-for="f in familles" :key="f.titre" class="bg-white p-7">
            <div class="flex items-center gap-3">
              <span class="w-9 h-9 rounded-full flex items-center justify-center bg-brand-orange/10 text-brand-orange" aria-hidden="true">
                <svg v-if="f.icone === 'point'" class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 21s-6-5.2-6-10a6 6 0 1112 0c0 4.8-6 10-6 10z"/><circle cx="12" cy="11" r="2.2"/></svg>
                <svg v-else class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M4 19L20 5"/><path d="M4 12l8 7M12 5l8 7" opacity=".45"/></svg>
              </span>
              <h3 class="font-display font-bold text-lg text-brand-dark">{{ f.titre }}</h3>
            </div>
            <ul class="mt-5 flex flex-wrap gap-2">
              <li v-for="e in f.items" :key="e" class="px-2.5 py-1 rounded bg-brand-cream text-sm text-brand-dark">{{ e }}</li>
            </ul>
            <p v-if="f.selon" class="mt-4 text-sm text-brand-mid leading-relaxed"><span class="font-mono text-[11px] uppercase tracking-wider">Selon les cas</span> — {{ f.selon }}</p>
          </div>
        </div>
      </div>

      <!-- Différenciant : vraies équidistances -->
      <div class="mt-10 sm:mt-16 grid lg:grid-cols-12 gap-8 lg:gap-14 items-center bg-brand-dark text-white rounded-lg p-6 sm:p-12" v-reveal>
        <div class="lg:col-span-6">
          <p class="font-mono text-[11px] uppercase tracking-wider text-brand-orange-bright mb-3">— Ce qui nous distingue</p>
          <h3 class="font-display font-extrabold text-2xl sm:text-3xl leading-tight">Les vraies équidistances, là où les obligations se superposent</h3>
          <p class="mt-5 text-white/80 leading-relaxed">
            Quand les OLD de plusieurs installations se recouvrent, la zone commune est partagée selon la
            <span class="text-white font-semibold">ligne d'équidistance</span> : chacun débroussaille la partie la plus proche de ses propres installations.
          </p>
          <ul class="mt-6 space-y-3">
            <li v-for="p in points" :key="p" class="flex items-start gap-3 text-white/90 leading-relaxed">
              <span class="mt-2 w-1.5 h-1.5 rounded-full bg-brand-orange-bright flex-none"></span>{{ p }}
            </li>
          </ul>
        </div>

        <!-- Schéma : deux installations, recouvrement partagé par la ligne d'équidistance -->
        <div class="lg:col-span-6">
          <svg viewBox="0 0 400 240" class="w-full" role="img" aria-label="Deux zones OLD qui se recouvrent, partagées par la ligne d'équidistance">
            <defs>
              <clipPath id="cl-a"><circle cx="150" cy="120" r="92" /></clipPath>
              <clipPath id="cl-b"><circle cx="250" cy="120" r="92" /></clipPath>
            </defs>
            <circle cx="150" cy="120" r="92" fill="#E8651A" fill-opacity=".28" stroke="#E8651A" stroke-width="1.5" />
            <circle cx="250" cy="120" r="92" fill="#5DADE2" fill-opacity=".28" stroke="#5DADE2" stroke-width="1.5" />
            <!-- recouvrement : moitié la plus proche de A (gauche) / de B (droite) -->
            <g clip-path="url(#cl-b)"><rect x="0" y="0" width="200" height="240" fill="#E8651A" fill-opacity=".5" clip-path="url(#cl-a)" /></g>
            <g clip-path="url(#cl-a)"><rect x="200" y="0" width="200" height="240" fill="#5DADE2" fill-opacity=".5" clip-path="url(#cl-b)" /></g>
            <path d="M200 28 L200 212" stroke="#fff" stroke-width="2" stroke-dasharray="6 5" />
            <!-- installations -->
            <rect x="140" y="110" width="20" height="20" fill="#1B2A3B" stroke="#F5CF27" stroke-width="2.5" />
            <rect x="240" y="110" width="20" height="20" fill="#1B2A3B" stroke="#F5CF27" stroke-width="2.5" />
            <text x="150" y="152" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="11" fill="#fff">A</text>
            <text x="250" y="152" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="11" fill="#fff">B</text>
            <text x="200" y="20" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10" fill="#fff">ligne d'équidistance</text>
          </svg>
          <p class="mt-2 text-center font-mono text-[11px] text-white/60">Schéma illustratif : la zone commune est répartie selon la proximité.</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const familles = [
  {
    titre: 'Enjeux ponctuels', icone: 'point',
    items: ['Bâtiments', 'Piscines', 'Parkings', 'Cimetières', 'Terrains de sport', 'Panneaux solaires', 'Éoliennes', 'Antennes (dont antennes de réseau)', 'Pylônes', 'Postes de transformation', 'Réservoirs'],
    selon: 'terrains en zone U, lotissements, ZAC et campings.',
  },
  {
    titre: 'Enjeux linéaires', icone: 'ligne',
    items: ['Routes et autoroutes', 'Voies privées d\'accès', 'Voies ferrées', 'Lignes électriques BT', 'Lignes électriques HTA', 'Lignes électriques THT'],
  },
]
const points = [
  'Une répartition juste entre les obligés d\'une même parcelle : gestionnaires, propriétaire, exploitants.',
  'La base objective d\'une convention de partage des travaux et des coûts.',
  'Chaque obligé connaît sa quote-part au plus près de ses installations.',
]
</script>
