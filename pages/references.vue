<template>
  <div>
    <PageHero eyebrow="Expertise & Références" idx="05"
      title="Ce que nous avons fait, et où"
      intro="Des réalisations réelles, des pistes DFCI du Golfe de Saint-Tropez au domaine de Pont Royal : servitudes, plans communaux OLD, « Défendabilité » et permis refusés qu'il a fallu défendre." />

    <!-- Méthode -->
    <section class="section">
      <div class="container-x">
        <SectionHeader eyebrow="Notre méthode" title="Comment nous travaillons" />
        <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-10">
          <div v-for="(m, i) in methode" :key="m.title" v-reveal="i * 80" class="border-t-2 border-brand-orange pt-5">
            <span class="idx">{{ String(i + 1).padStart(2, '0') }}</span>
            <h3 class="mt-2 font-display font-bold text-xl text-brand-dark">{{ m.title }}</h3>
            <p class="mt-3 text-brand-mid leading-relaxed">{{ m.desc }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Réalisations par catégorie -->
    <section v-for="(cat, ci) in categories" :key="cat.titre"
      class="section" :class="ci % 2 === 1 ? 'bg-brand-cream border-y border-brand-dark/10' : ''">
      <div class="container-x">
        <SectionHeader :eyebrow="cat.eyebrow" :title="cat.titre" :intro="cat.intro" />
        <!-- Servitudes : trois colonnes ouvertes, filet orange -->
        <div v-if="cat.layout === 'cols'" class="mt-10 grid md:grid-cols-3 gap-x-10 gap-y-10">
          <article v-for="(r, i) in cat.items" :key="r.titre" v-reveal="i * 80" class="border-t-2 border-brand-orange pt-5">
            <span class="idx">{{ String(i + 1).padStart(2, '0') }}</span>
            <h3 class="mt-2 font-display font-bold text-xl text-brand-dark leading-snug">{{ r.titre }}</h3>
            <p v-if="r.dep" class="mt-1 font-mono text-[11px] uppercase tracking-wider text-brand-orange-deep">{{ r.dep }}</p>
            <p class="mt-3 text-sm text-brand-mid leading-relaxed">{{ r.desc }}</p>
          </article>
        </div>

        <!-- Domaines : une référence phare + deux secondaires -->
        <div v-else-if="cat.layout === 'feature'" class="mt-10 grid lg:grid-cols-12 gap-6">
          <article v-reveal class="lg:col-span-7 rounded-xl bg-brand-dark text-white p-7 sm:p-10 flex flex-col">
            <p class="font-mono text-[11px] uppercase tracking-wider text-brand-orange-bright">À la une · {{ cat.items[0].dep }}</p>
            <h3 class="mt-3 font-display font-bold text-2xl sm:text-3xl leading-tight">{{ cat.items[0].titre }}</h3>
            <p v-if="cat.items[0].sub" class="mt-1 text-sm text-white/55">{{ cat.items[0].sub }}</p>
            <p class="mt-5 text-white/75 leading-relaxed">{{ cat.items[0].desc }}</p>
          </article>
          <div class="lg:col-span-5 grid gap-6">
            <article v-for="(r, i) in cat.items.slice(1)" :key="r.titre" v-reveal="(i + 1) * 80" class="rounded-xl border border-brand-dark/10 bg-white p-6 sm:p-7">
              <p class="font-mono text-[10px] uppercase tracking-wider text-brand-orange">{{ r.dep }}</p>
              <h3 class="mt-2 font-display font-bold text-xl text-brand-dark">{{ r.titre }}</h3>
              <p class="mt-2 text-sm text-brand-mid leading-relaxed">{{ r.desc }}</p>
            </article>
          </div>
        </div>

        <!-- Particuliers : cartes « dossier » avec commune en tête -->
        <div v-else class="mt-10 grid md:grid-cols-2 gap-6">
          <article v-for="(r, i) in cat.items" :key="r.titre" v-reveal="(i % 2) * 80" class="rounded-xl bg-white border border-brand-dark/10 border-l-4 border-l-brand-orange p-6 sm:p-7">
            <p class="flex items-center gap-1.5 font-mono text-[11px] uppercase tracking-wider text-brand-orange-deep">
              <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2a7 7 0 00-7 7c0 5 7 13 7 13s7-8 7-13a7 7 0 00-7-7zm0 9.5A2.5 2.5 0 1112 6.5a2.5 2.5 0 010 5z"/></svg>{{ r.dep }}
            </p>
            <h3 class="mt-2 font-display font-bold text-lg text-brand-dark leading-snug">{{ r.titre }}</h3>
            <p class="mt-2 text-sm text-brand-mid leading-relaxed">{{ r.desc }}</p>
          </article>
        </div>
        <p v-if="cat.note" class="mt-8 text-sm text-brand-mid border-l-2 border-brand-dark/15 pl-4 max-w-3xl">{{ cat.note }}</p>
      </div>
    </section>

    <!-- Témoignage -->
    <section class="section bg-brand-dark text-white">
      <div class="container-x max-w-3xl" v-reveal>
        <p class="eyebrow mb-6 !text-brand-orange-bright">— Témoignage</p>
        <blockquote class="font-display font-medium text-2xl sm:text-[1.7rem] leading-snug text-white/40 italic">
          « Témoignage à venir — en cours de validation par l'AFUL Générale de Pont Royal. »
        </blockquote>
        <p class="mt-6 text-white/40 text-sm">— [Prénom NOM], [fonction], AFUL Générale de Pont Royal (Mallemort)</p>
      </div>
    </section>

    <!-- Outils déployés -->
    <section class="section">
      <div class="container-x">
        <SectionHeader eyebrow="Outils déployés" title="Nos applications sur le terrain" />
        <div class="mt-10 grid sm:grid-cols-2 gap-6">
          <a v-for="o in outils" :key="o.nom" :href="o.url" target="_blank" rel="noopener" class="group rounded-xl border border-brand-dark/10 bg-white p-7 sm:p-8 hover:border-brand-orange/50 hover:shadow-lg transition">
            <div class="flex items-center justify-between gap-4">
              <h3 class="font-display font-bold text-2xl text-brand-dark group-hover:text-brand-orange transition">{{ o.nom }}</h3>
              <svg class="w-5 h-5 text-brand-mid group-hover:text-brand-orange transition flex-none" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M7 17L17 7M17 7H9m8 0v8"/></svg>
            </div>
            <p class="mt-3 text-brand-mid leading-relaxed">{{ o.desc }}</p>
          </a>
        </div>
      </div>
    </section>

    <!-- Certifications -->
    <section class="section bg-brand-cream border-t border-brand-dark/10">
      <div class="container-x">
        <SectionHeader eyebrow="Confiance" title="Nos garanties" />
        <ul class="mt-6 flex flex-wrap gap-3">
          <li v-for="(g, i) in garanties" :key="g" v-reveal="i * 60" class="inline-flex items-center gap-2 rounded-full bg-white border border-brand-dark/10 px-4 py-2.5 text-sm text-brand-dark">
            <svg class="w-4 h-4 text-brand-forest flex-none" fill="none" stroke="currentColor" stroke-width="3" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/></svg>{{ g }}
          </li>
        </ul>
      </div>
    </section>

    <CtaBand />
  </div>
</template>

<script setup>
const methode = [
  { title: 'Écouter', desc: "Nous commençons par le territoire : ses enjeux, ses contraintes, ce que la commune ou le propriétaire a déjà tenté." },
  { title: 'Étudier', desc: "Nous analysons le risque, les arrêtés et les règles qui s'appliquent, sur le terrain autant que sur les cartes." },
  { title: 'Cartographier', desc: "Nous produisons une donnée précise, que vos services peuvent ouvrir et utiliser tout de suite." },
  { title: 'Prouver', desc: "Chaque étape est documentée et datée, pour que vous puissiez démontrer votre conformité." },
]

const categories = [
  {
    eyebrow: 'Servitudes DFCI', titre: 'Réseaux intercommunaux', layout: 'cols',
    intro: 'Création, régularisation et cartographie des servitudes de passage et d\'aménagement DFCI.',
    items: [
      { titre: 'CC du Golfe de Saint-Tropez', dep: '12 communes · Var', desc: "Dossier de servitude de la piste DFCI E706 « Les Brugassières », pour pérenniser un réseau de plus de 234 km de pistes et 116 citernes protégeant plus de 3 000 habitations en interface. La régularisation foncière sécurise l'entretien, l'accès des secours et l'éligibilité au FEADER à l'horizon 2028." },
      { titre: 'CC du Pays de Fayence', dep: 'Var', desc: "Procédure et dossiers de servitudes DFCI du réseau PIDAF : analyse DFCI, concertation avec les propriétaires, présentation en sous-commission. Chaque ouvrage fait l'objet d'une notice technique et environnementale (Natura 2000, PNA Tortue d'Hermann et Lézard ocellé)." },
      { titre: 'CC Cœur du Var', dep: 'Var', desc: "Études de servitudes DFCI sur le réseau de pistes stratégiques : mise en conformité, aires de croisement et reprise d'ouvrages anciens, en lien avec le SDIS. La plus importante référence servitudes de PyroVigil, en accord-cadre." },
    ],
  },
  {
    eyebrow: 'Études communales & domaines', titre: 'Collectivités & grands domaines', layout: 'feature',
    items: [
      { titre: 'Domaine de Pont Royal — Mallemort', dep: 'Bouches-du-Rhône', sub: 'AFUL Générale de Pont Royal', desc: "« Défendabilité » sur 198,3 ha et 1 424 parcelles : ~150 ha d'OLD cartographiés au LiDAR HD, une conformité initiale < 10 %, un déficit de points d'eau et 67 virages non conformes, puis un plan d'action et un plan d'évacuation exploitables. L'étude articule défense contre le feu et biodiversité (ZPS Natura 2000 à 74 %, habitat de l'Outarde canepetière)." },
      { titre: 'Grimaud', dep: 'Var', desc: "Diagnostic d'accessibilité des voies de desserte au titre du porter à connaissance risque incendie, intégrant PLU, règlement DECI et PPRIF pour rationaliser les accès et organiser les interfaces habitat-forêt." },
      { titre: 'Artigues', dep: 'Var', desc: "Plan OLD communal et données géospatiales exploitables, remises aux services de la commune sous forme de couches SIG prêtes à l'emploi." },
    ],
    note: 'Également : Velaux et Manosque (SIG réglementaire communal) · GÉOSEL / GÉOMÉTHANE (Alpes-de-Haute-Provence, sites industriels sensibles) · un gestionnaire national de l\'eau (OLD des citernes et réservoirs).',
  },
  {
    eyebrow: 'Permis de construire & « Défendabilité »', titre: 'Particuliers : des permis à sauver',
    intro: 'Analyses contradictoires et diagnostics de « Défendabilité » pour débloquer, sauver ou obtenir une autorisation d\'urbanisme.',
    cols2: true,
    items: [
      { titre: 'Maison en interface forêt', dep: 'Cavalaire-sur-Mer (83)', desc: "Après deux refus de permis modificatif en zone d'aléa très fort, un diagnostic de synthèse de la « Défendabilité » a posé les bases d'un dossier renégocié avec l'administration, pour ramener le projet dans le cadre de l'article R.111-2 et rouvrir l'instruction." },
      { titre: 'Division parcellaire (3 villas)', dep: 'Six-Fours-les-Plages (83)', desc: "Pré-analyse de faisabilité chiffrant la probabilité d'obtention du permis au regard du risque incendie (R.111-2), appuyée sur l'analyse LiDAR HD des houppiers et la jurisprudence récente de la CAA de Marseille." },
      { titre: 'Villa individuelle', dep: 'Saint-Mandrier-sur-Mer (83)', desc: "Face à une procédure de retrait de permis après avis défavorable du SDIS, réponse point par point aux six motifs et dimensionnement d'une citerne DFCI de 120 m³ : avis motivé favorable, sans extension du linéaire à défendre." },
      { titre: 'Permis d\'aménager « Parc de Cavalaire »', dep: 'Cavalaire-sur-Mer (83)', desc: "Étude de danger incendie avec calcul fin de l'aléa projeté (méthode CEMAGREF), faisant passer le secteur de « fort à très fort » à « modéré » après travaux et OLD. Voirie, DECI et mesures constructives dimensionnées pour un avis favorable." },
    ],
  },
]

const outils = [
  { nom: 'PyrOLD', url: 'https://pyrold.fr', desc: 'Gestion communale des OLD à la parcelle, déployée sur 52 départements.' },
  { nom: 'CartOrange CCFF', url: 'https://ccff.alwaysdata.net', desc: 'Suivi en temps réel des patrouilles des Comités Communaux Feux de Forêts.' },
]

const garanties = [
  'Organisme de formation certifié Qualiopi',
  'Hébergement des données en France / UE',
  'Conformité RGPD',
  'Assurance responsabilité civile professionnelle',
]
</script>
