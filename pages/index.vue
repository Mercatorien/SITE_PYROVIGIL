<template>
  <div>
    <!-- ══ HERO ══ -->
    <!-- Le hero remplit exactement l'écran sous l'en-tête (mobile comme PC), comme une diapositive ; le bandeau de mots-clés apparaît en défilant -->
    <section class="relative overflow-hidden bg-brand-cream border-b border-brand-dark/10">
      <div class="relative flex items-center min-h-[calc(100svh-65px)] sm:min-h-[calc(100svh-81px)] lg:min-h-[calc(100svh-97px)]">
      <!-- Mobile / tablette : relief (courbes de niveau) et cône de propagation du feu en fond, en transparence derrière le texte -->
      <div class="lg:hidden pointer-events-none select-none absolute inset-0 z-0 overflow-hidden" aria-hidden="true">
        <img :src="asset('/img/courbes-niveau.webp')" alt="" class="absolute inset-0 w-full h-full object-cover object-right opacity-40" />
        <div class="absolute -right-[18%] top-1/2 -translate-y-1/2 w-[135%] sm:w-[80%] aspect-square opacity-80"><HeroFireMap /></div>
        <div class="absolute inset-0 bg-gradient-to-b from-brand-cream/50 via-brand-cream/20 to-brand-cream/50"></div>
      </div>
      <!-- Carte des OLD plein cadre sur le tiers droit (extrait réel de la démo PyrOLD, Cuers), fondue vers la gauche -->
      <div class="hidden lg:block absolute inset-y-0 right-0 w-1/3 z-0 fade-up" style="animation-delay:.4s">
        <ClientOnly>
          <PyroldMiniMap hero />
          <template #fallback><div class="w-full h-full bg-brand-dark/90"></div></template>
        </ClientOnly>
        <!-- dégradé vertical : bord gauche fondu dans le fond crème -->
        <div class="pointer-events-none absolute inset-y-0 left-0 w-2/5 hero-map-fade"></div>
        <!-- légende et accès -->
        <ul class="pointer-events-none absolute top-5 right-5 space-y-1.5 rounded-lg bg-brand-dark/75 backdrop-blur px-3 py-2.5 font-mono text-[10px] text-white">
          <li class="flex items-center gap-2"><span class="w-3.5 h-3.5 rounded-sm" style="background:conic-gradient(#e8651a 0 25%,#2e86c1 0 50%,#f5b041 0 75%,#16a085 0)"></span>OLD des parcelles</li>
          <li class="flex items-center gap-2"><span class="w-3.5 h-3.5 rounded-sm border border-red-500" style="background:repeating-linear-gradient(45deg,#cc0000 0 1.5px,transparent 1.5px 4px)"></span>OLD des routes</li>
          <li class="flex items-center gap-2"><span class="w-3.5 h-3.5 rounded-sm border-2 border-[#F5CF27]"></span>Installations soumises</li>
        </ul>
        <NuxtLink to="/pyrold" class="absolute bottom-5 right-5 inline-flex items-center gap-2 rounded-full bg-brand-dark/80 backdrop-blur px-4 py-2 font-mono text-[11px] text-white hover:bg-brand-orange transition">
          Démo · Cuers (Var) — Découvrir PyrOLD
          <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-width="2" d="M5 12h14m0 0l-6-6m6 6l-6 6"/></svg>
        </NuxtLink>
      </div>
      <div class="relative z-10 container-x w-full pt-10 pb-12 sm:pt-24 sm:pb-28 lg:py-12 grid lg:grid-cols-12 gap-10 items-center">
        <div class="lg:col-span-7 hero-intro">
          <p class="eyebrow mb-4 sm:mb-6 fade-up" style="animation-delay:.05s">Experts en défense des forêts contre l'incendie</p>
          <h1 class="font-display font-extrabold text-[2.15rem] sm:text-[3.4rem] leading-[1.08] tracking-tight text-brand-dark">
            <span v-for="(t, i) in titreMots" :key="i" class="word-mask">
              <span class="word" :class="t.hl ? 'text-brand-orange' : ''"
                :style="{ animationDelay: (0.15 + i * 0.03) + 's' }">{{ t.w }}</span>
            </span>
          </h1>
          <p class="mt-5 sm:mt-7 text-base sm:text-lg text-brand-mid max-w-xl leading-relaxed fade-up" style="animation-delay:.62s">
            Bureau d'études et centre de formation spécialisé en défense des forêts contre l'incendie, PyroVigil développe des outils de pointe — obligations de débroussaillement, cartographie de l'aléa, analyse LiDAR — au service des <span class="text-brand-dark font-semibold">collectivités</span>, des <span class="text-brand-dark font-semibold">professionnels</span> et des <span class="text-brand-dark font-semibold">particuliers</span>.
          </p>
          <div class="mt-7 sm:mt-9 flex flex-wrap items-center gap-x-6 gap-y-4 fade-up" style="animation-delay:.76s">
            <NuxtLink to="/contact" class="btn btn-primary">Demander une démonstration</NuxtLink>
            <NuxtLink to="/prestations" class="link-arrow">Découvrir nos prestations
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-width="2" d="M5 12h14m0 0l-6-6m6 6l-6 6"/></svg>
            </NuxtLink>
          </div>
        </div>

      </div>
      </div>

      <!-- Bandeau de domaines défilant -->
      <div class="relative z-10">
        <MarqueeBand :items="motsCles" />
      </div>
    </section>

    <!-- ══ CHIFFRES CLÉS ══ -->
    <section class="border-b border-brand-dark/10">
      <div class="container-x grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-x-6 md:gap-x-0 md:divide-x divide-brand-dark/10">
        <div v-for="s in stats" :key="s.label" :class="s.mobileHide ? 'max-md:hidden' : ''" class="py-3.5 md:py-10 md:px-6 md:first:pl-0 border-b border-brand-dark/10 md:border-b-0 [&:nth-last-child(-n+2)]:border-b-0">
          <p class="font-display font-extrabold tracking-tight"
            :class="s.label2 ? 'text-xl md:text-2xl lg:text-[1.7rem] text-brand-orange' : 'text-2xl sm:text-4xl lg:text-[2.5rem] text-brand-dark'">
            {{ s.value }}
          </p>
          <p class="mt-0.5 md:mt-2 text-xs md:text-sm text-brand-mid leading-snug">{{ s.label }}</p>
        </div>
      </div>
    </section>

    <!-- ══ LE BUREAU D'ÉTUDES ══ -->
    <section class="section max-sm:!pb-4">
      <div class="container-x grid lg:grid-cols-12 gap-10">
        <div class="lg:col-span-5" v-reveal>
          <p class="eyebrow mb-3">— Le bureau d'études</p>
          <h2 class="h-section">Quarante-quatre ans de terrain forestier, pour protéger les personnes, les biens et les écosystèmes de l'incendie</h2>
          <div class="mt-8 sm:mt-10 hidden sm:block"><BurnedAreaChart /></div>
        </div>
        <div class="lg:col-span-7 lg:pl-2" v-reveal="80">
          <p class="text-xl sm:text-2xl leading-relaxed text-brand-dark font-display font-medium">
            Le réchauffement climatique augmente la sévérité et le nombre des feux, et allonge les périodes de risque.
          </p>
          <p class="mt-6 text-brand-mid leading-relaxed" :class="plus ? '' : 'hidden lg:block'">
            À l'horizon 2050, la surface des forêts métropolitaines exposée à un risque incendie élevé pourrait progresser de près de <span class="text-brand-dark font-semibold">50 %</span> <span class="font-mono text-[11px] text-brand-mid">(Météo-France)</span>, avec une multiplication de feux « hors-normes » face auxquels le modèle français de lutte est jugé insuffisant, notamment au regard des enjeux humains, environnementaux et économiques.
          </p>
          <p class="mt-6 text-brand-mid leading-relaxed">
            <span class="text-brand-dark font-semibold">PyroVigil</span> est un bureau d'études spécialisé dans la résilience et la protection des personnes, des biens et des écosystèmes face aux feux de forêt. Composée de spécialistes issus de l'<span class="text-brand-dark font-semibold">ONF</span> et de la <span class="text-brand-dark font-semibold">DFCI</span>, notre équipe conseille et accompagne propriétaires et gestionnaires dans l'analyse du risque et la mise en sécurité, dans le respect des nombreuses réglementations en vigueur.
          </p>
          <p class="mt-4 text-brand-mid leading-relaxed" :class="plus ? '' : 'hidden lg:block'">
            Nous intervenons depuis l'étude du zonage des <span class="text-brand-dark font-semibold">Obligations Légales de Débroussaillement</span> jusqu'à l'étude technique détaillée d'aménagements accroissant fortement la résilience au feu. Nous accompagnons également acquéreurs, vendeurs et professionnels dans le diagnostic de conformité réglementaire et les attestations obligatoires, et assurons la formation des entreprises de jardins et d'espaces verts aux OLD.
          </p>

          <button type="button" class="lg:hidden mt-1 -mb-1 text-sm italic text-brand-mid/70 underline underline-offset-4 decoration-brand-mid/30" @click="plus = !plus">{{ plus ? 'Réduire' : 'Lire la suite' }}</button>
          <div class="sm:hidden mt-12"><BurnedAreaChart /></div>

          <!-- Engagement environnemental -->
          <div class="mt-10 sm:mt-10 mx-2 sm:mx-0 border-l-2 border-brand-forest pl-5 pr-2 sm:pr-0">
            <p class="text-brand-dark leading-relaxed max-sm:italic max-sm:text-[0.95rem]">
              Toutes nos préconisations intègrent la <span class="font-semibold">protection de l'environnement et des paysages</span> : nous protégeons aussi votre cadre de vie et sa biodiversité.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- ══ NOTRE SUITE D'OUTILS (vitrine) ══ -->
    <section class="section bg-brand-cream border-y border-brand-dark/10">
      <div class="container-x">
        <div v-reveal class="mb-12 sm:mb-14 max-w-2xl">
          <p class="eyebrow mb-3">— Notre suite d'outils</p>
          <h2 class="h-section">Voir la donnée, pas seulement la lire</h2>
          <p class="mt-5 text-brand-mid leading-relaxed">
            Nos outils s'alimentent mutuellement : le moteur génère les OLD, la donnée LiDAR nourrit l'aléa, et PyrOLD restitue et pilote l'ensemble — de la parcelle au terrain.
          </p>
        </div>

        <div class="snap-row grid sm:grid-cols-2 lg:grid-cols-3 gap-px bg-brand-dark/10 border border-brand-dark/10" @scroll.passive="onSuiteScroll">
          <!-- 01 · PyrOLD : mini-carto live (ortho + parcelles + installations OLD) -->
          <div v-reveal class="bg-white p-5 sm:p-7 flex flex-col">
            <div class="aspect-square overflow-hidden rounded-md border border-brand-dark/10 bg-brand-cream mb-6 max-sm:pointer-events-none">
              <ClientOnly>
                <PyroldMiniMap />
                <template #fallback>
                  <div class="w-full h-full flex items-center justify-center font-mono text-[11px] text-brand-mid">carte…</div>
                </template>
              </ClientOnly>
            </div>
            <span class="idx">01</span>
            <h3 class="mt-3 font-display font-bold text-xl text-brand-dark">
              <a href="https://pyrold.fr/" target="_blank" rel="noopener"
                class="inline-flex items-center gap-1.5 hover:text-brand-orange transition group/link">PyrOLD.fr
                <svg class="w-4 h-4 opacity-40 group-hover/link:opacity-100 group-hover/link:translate-x-0.5 transition" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-width="2" d="M7 17L17 7M17 7H9m8 0v8"/></svg>
              </a>
            </h3>
            <p class="mt-3 text-brand-mid leading-relaxed">Cartographie et pilotage des OLD — du territoire communal à la parcelle.</p>
          </div>

          <!-- 02 · Cartographie de l'aléa (image existante) -->
          <div v-reveal="70" class="bg-white p-5 sm:p-7 flex flex-col">
            <div class="aspect-square overflow-hidden rounded-md border border-brand-dark/10 bg-brand-cream mb-6">
              <img :src="asset('/img/old-cuers.webp')" alt="Cartographie de l'aléa — commune de Cuers"
                loading="lazy" decoding="async" class="w-full h-full object-cover" />
            </div>
            <span class="idx">02</span>
            <h3 class="mt-3 font-display font-bold text-xl text-brand-dark">Cartographie de l'aléa</h3>
            <p class="mt-3 text-brand-mid leading-relaxed">Donnée fine à 50 m, méthode transparente, complémentaire de la donnée préfectorale.</p>
          </div>

          <!-- 03 · Analyse LiDAR : visualiseur interactif (iframe) -->
          <div v-reveal="140" class="bg-white p-5 sm:p-7 flex flex-col">
            <div class="aspect-square overflow-hidden rounded-md border border-brand-dark/10 bg-brand-dark mb-6">
              <iframe :src="asset('/lidar/index.html')" class="w-full h-full block border-0 max-sm:pointer-events-none" loading="lazy"
                title="Visualiseur LiDAR — nuage de points classé (Cuers)"></iframe>
            </div>
            <span class="idx">03</span>
            <h3 class="mt-3 font-display font-bold text-xl text-brand-dark">Analyse LiDAR</h3>
            <p class="mt-3 text-brand-mid leading-relaxed">Biomasse par strate, structure verticale de la végétation et segmentation des houppiers des arbres.</p>
          </div>
        </div>
        <div class="sm:hidden mt-3 flex items-center justify-between" aria-hidden="true">
          <div class="flex gap-2">
            <span v-for="i in 3" :key="i" class="h-1.5 rounded-full transition-all" :class="i - 1 === suiteIdx ? 'w-5 bg-brand-orange' : 'w-1.5 bg-brand-dark/20'"></span>
          </div>
          <span class="inline-flex items-center gap-1.5 font-mono text-[11px] text-brand-mid transition-opacity" :class="suiteIdx < 2 ? 'opacity-100' : 'opacity-0'">
            glissez pour voir les 3 outils
            <svg class="w-3.5 h-3.5 nudge-x" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M14 5l7 7m0 0l-7 7m7-7H3"/></svg>
          </span>
        </div>
      </div>
    </section>

    <!-- ══ NOS OUTILS EN LIGNE ══ -->
    <section class="section">
      <div class="container-x">
        <p class="eyebrow mb-3">— Nos outils en ligne</p>
        <h2 class="h-section max-w-2xl">Deux outils métier que nous avons créés pour nos clients</h2>
        <div class="grid sm:grid-cols-2 gap-px bg-brand-dark/10 border border-brand-dark/10 mt-8">
          <a v-for="o in outils" :key="o.nom" :href="o.url" target="_blank" rel="noopener"
            class="group bg-white p-8 hover:bg-brand-cream/50 transition">
            <div class="flex items-center justify-between gap-4">
              <h3 class="font-display font-bold text-xl text-brand-dark group-hover:text-brand-orange transition">{{ o.nom }}</h3>
              <svg class="w-4 h-4 text-brand-mid group-hover:text-brand-orange transition flex-none" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M7 17L17 7M17 7H9m8 0v8"/></svg>
            </div>
            <p class="mt-3 text-brand-mid leading-relaxed">{{ o.desc }}</p>
            <span class="mt-4 inline-block font-mono text-[11px] uppercase tracking-wider text-brand-orange">{{ o.lien }}</span>
          </a>
        </div>
      </div>
    </section>

    <!-- ══ NOS PRESTATIONS ══ -->
    <section class="section bg-brand-cream border-y border-brand-dark/10">
      <div class="container-x">
        <div class="flex items-end justify-between gap-6 mb-6 sm:mb-10">
          <div>
            <p class="eyebrow mb-3">— Nos prestations</p>
            <h2 class="h-section max-w-2xl">Défendabilité, plans OLD, permis de construire, servitudes : nos principaux dossiers</h2>
          </div>
          <NuxtLink to="/prestations" class="link-arrow hidden sm:inline-flex whitespace-nowrap">Tout voir
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-width="2" d="M5 12h14m0 0l-6-6m6 6l-6 6"/></svg>
          </NuxtLink>
        </div>


        <NuxtLink v-for="(p, i) in prestations" :key="p.title" to="/prestations" v-reveal="i * 70"
          class="group grid md:grid-cols-12 gap-4 md:gap-8 items-baseline py-5 sm:py-7 border-t border-brand-dark/10 hover:bg-brand-cream/60 transition -mx-5 px-5 sm:-mx-6 sm:px-6">
          <span class="idx md:col-span-1">{{ String(i + 1).padStart(2, '0') }}</span>
          <h3 class="md:col-span-4 font-display font-bold text-xl text-brand-dark group-hover:text-brand-orange transition">{{ p.title }}</h3>
          <p class="md:col-span-6 text-brand-mid leading-relaxed">{{ p.desc }}</p>
          <span class="md:col-span-1 text-right text-brand-orange opacity-0 group-hover:opacity-100 transition">
            <svg class="w-5 h-5 inline" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-width="2" d="M5 12h14m0 0l-6-6m6 6l-6 6"/></svg>
          </span>
        </NuxtLink>
        <div class="border-t border-brand-dark/10"></div>
      </div>
    </section>

    <!-- ══ FOCUS PyrOLD ══ -->
    <section class="section">
      <div class="container-x grid lg:grid-cols-2 gap-12 lg:gap-16 items-center">
        <div class="border-l-2 border-brand-orange pl-8" v-reveal>
          <p class="eyebrow mb-3">— Notre outil</p>
          <h2 class="h-section">PyrOLD, l'application de gestion des OLD</h2>
          <p class="mt-5 text-brand-mid leading-relaxed max-w-lg">
            Cartographie automatique parcelle par parcelle, suivi du débroussaillement, génération des courriers (mises en demeure, LRAR, saisines préfet), mode citoyen et exports en un clic. Hébergé en France, conforme RGPD.
          </p>
          <ul class="mt-7 space-y-3">
            <li v-for="f in pyroldFeatures" :key="f" class="flex items-start gap-3 text-brand-dark">
              <span class="mt-2 w-2 h-2 bg-brand-orange flex-none"></span>{{ f }}
            </li>
          </ul>
          <div class="mt-9 flex flex-wrap items-center gap-6">
            <a href="https://pyrold.fr/" target="_blank" rel="noopener" class="btn btn-primary">Tester la démo</a>
            <NuxtLink to="/pyrold" class="link-arrow">Page produit
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-width="2" d="M5 12h14m0 0l-6-6m6 6l-6 6"/></svg>
            </NuxtLink>
          </div>
        </div>
        <!-- Carrousel des vues produit (desktop) + mockup mobile -->
        <div v-reveal="120" class="pr-3 sm:pr-5">
          <PyroldShowcase />
        </div>
      </div>
    </section>

    <!-- ══ À QUI L'ON S'ADRESSE ══ -->
    <section class="section bg-white border-y border-brand-dark/10">
      <div class="container-x">
        <p class="eyebrow mb-3">— À qui l'on s'adresse</p>
        <h2 class="font-display font-extrabold text-brand-dark text-[1.75rem] sm:text-4xl lg:text-[2.6rem] leading-[1.12] tracking-tight max-w-2xl">
          Communes, professionnels, jardiniers, particuliers : chacun son besoin
        </h2>
        <!-- Mobile : un onglet par public, un seul panneau à la fois -->
        <div class="sm:hidden mt-8">
          <div class="grid grid-cols-2 gap-2" role="tablist" aria-label="Publics">
            <button v-for="(a, i) in publics" :key="a.cat" type="button" role="tab" :aria-selected="pubActif === i"
              class="rounded-lg px-3 py-2.5 text-left font-display font-semibold text-sm leading-tight transition border"
              :class="pubActif === i ? 'bg-brand-orange border-brand-orange text-white' : 'border-brand-dark/15 text-brand-dark/75 bg-brand-cream'"
              @click="pubActif = i">{{ a.cat }}</button>
          </div>
          <div class="mt-5 rounded-lg bg-brand-cream border border-brand-dark/10 p-5" :key="pubActif">
            <h3 class="font-display font-bold text-xl text-brand-dark">{{ publics[pubActif].sub }}</h3>
            <p class="mt-3 text-sm text-brand-mid leading-relaxed">{{ publics[pubActif].desc }}</p>
            <p class="mt-5 font-mono text-[11px] uppercase tracking-wider text-brand-orange-deep">Vos besoins</p>
            <ul class="mt-2 space-y-2">
              <li v-for="b in publics[pubActif].besoins" :key="b" class="flex gap-2.5 text-sm text-brand-dark/85 leading-snug"><span class="mt-1.5 w-1.5 h-1.5 rounded-full bg-brand-orange flex-none"></span>{{ b }}</li>
            </ul>
            <p class="mt-5 font-mono text-[11px] uppercase tracking-wider text-brand-orange-deep">Notre réponse</p>
            <ul class="mt-2 space-y-2">
              <li v-for="o in publics[pubActif].offres" :key="o.t"><NuxtLink :to="o.to" class="text-sm font-semibold text-brand-dark underline decoration-brand-dark/25 underline-offset-4 hover:decoration-brand-orange">{{ o.t }} →</NuxtLink></li>
            </ul>
            <NuxtLink :to="publics[pubActif].cta.to" class="btn btn-primary mt-6 w-full justify-center">{{ publics[pubActif].cta.label }}</NuxtLink>
          </div>
        </div>
        <div class="hidden sm:grid mt-10 sm:mt-14 sm:grid-cols-2 gap-px bg-brand-dark/10 border border-brand-dark/10">
          <div v-for="(a, i) in publics" :key="a.cat" v-reveal="(i % 2) * 90" class="bg-brand-cream flex flex-col p-5 sm:p-7">
            <span class="font-mono text-[11px] uppercase tracking-wider text-brand-orange-deep">{{ a.cat }}</span>
            <h3 class="mt-2 font-display font-bold text-xl text-brand-dark">{{ a.sub }}</h3>
            <p class="mt-3 text-sm text-brand-mid leading-relaxed">{{ a.desc }}</p>
            <p class="mt-5 font-mono text-[11px] uppercase tracking-wider text-brand-orange-deep">Vos besoins</p>
            <ul class="mt-2 space-y-1.5">
              <li v-for="b in a.besoins" :key="b" class="flex gap-2.5 text-sm text-brand-dark/85 leading-snug"><span class="mt-1.5 w-1.5 h-1.5 rounded-full bg-brand-orange flex-none"></span>{{ b }}</li>
            </ul>
            <p class="mt-5 font-mono text-[11px] uppercase tracking-wider text-brand-orange-deep">Notre réponse</p>
            <ul class="mt-2 space-y-1.5 flex-1">
              <li v-for="o in a.offres" :key="o.t"><NuxtLink :to="o.to" class="text-sm font-semibold text-brand-dark underline decoration-brand-dark/25 underline-offset-4 hover:decoration-brand-orange">{{ o.t }} →</NuxtLink></li>
            </ul>
            <NuxtLink :to="a.cta.to" class="link-arrow mt-6">{{ a.cta.label }}
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-width="2" d="M5 12h14m0 0l-6-6m6 6l-6 6"/></svg>
            </NuxtLink>
          </div>
        </div>
      </div>
    </section>

    <!-- ══ NOS RÉFÉRENCES ══ -->
    <section class="section bg-brand-cream border-y border-brand-dark/10">
      <div class="container-x">
        <div class="flex items-end justify-between gap-6 mb-8 sm:mb-12">
          <div>
            <p class="eyebrow mb-3">— Ils nous font confiance</p>
            <h2 class="h-section max-w-2xl">Nos réalisations</h2>
          </div>
          <NuxtLink to="/references" class="link-arrow hidden sm:inline-flex whitespace-nowrap">Toutes nos références
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-width="2" d="M5 12h14m0 0l-6-6m6 6l-6 6"/></svg>
          </NuxtLink>
        </div>

        <div class="snap-row grid sm:grid-cols-2 lg:grid-cols-3 gap-px bg-brand-dark/10 border border-brand-dark/10" @scroll.passive="onRefScroll">
          <article v-for="(r, i) in references" :key="r.title" v-reveal="(i % 3) * 70" class="bg-white p-5 sm:p-7 flex flex-col">
            <div class="flex h-1.5 mb-6 overflow-hidden rounded-full">
              <span v-for="c in r.palette" :key="c" class="flex-1" :style="{ background: c }"></span>
            </div>
            <div class="flex flex-wrap gap-2 mb-4">
              <span class="font-mono text-[10px] uppercase tracking-wider px-2 py-1 bg-brand-orange/10 text-brand-orange-deep">{{ r.dom }}</span>
              <span class="font-mono text-[10px] uppercase tracking-wider px-2 py-1 bg-brand-dark/5 text-brand-mid">{{ r.ter }}</span>
            </div>
            <h3 class="font-display font-bold text-lg text-brand-dark leading-snug">{{ r.title }}</h3>
            <p class="mt-3 text-sm text-brand-mid leading-relaxed flex-1 max-sm:line-clamp-5">{{ r.desc }}</p>
            <NuxtLink v-if="r.interne" :to="r.interne"
              class="group mt-3 inline-flex items-center gap-1.5 self-start font-mono text-[11px] uppercase tracking-wider text-brand-orange-deep border border-brand-orange/40 hover:bg-brand-orange/10 transition px-2.5 py-1.5 rounded">
              {{ r.linkLabel || 'Voir l\'application' }}
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 12h14m0 0l-6-6m6 6l-6 6"/></svg>
            </NuxtLink>
            <a v-else-if="r.link" :href="r.link" target="_blank" rel="noopener"
              class="group mt-3 inline-flex items-center gap-1.5 self-start font-mono text-[11px] uppercase tracking-wider text-brand-orange-deep border border-brand-orange/40 hover:bg-brand-orange/10 transition px-2.5 py-1.5 rounded">
              {{ r.linkLabel || 'Voir l\'application' }}
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M7 17L17 7M17 7H9m8 0v8"/></svg>
            </a>
            <p v-else-if="r.note" class="mt-3 inline-block font-mono text-[10px] uppercase tracking-wider text-brand-orange border border-dashed border-brand-orange/40 bg-brand-orange/5 px-2 py-1">{{ r.note }}</p>
            <div class="mt-5 pt-4 border-t border-brand-dark/10 flex items-center justify-between font-mono text-[11px] text-brand-mid">
              <span>{{ r.type }}</span><span>{{ r.year }}</span>
            </div>
          </article>
        </div>
        <div class="sm:hidden mt-3 flex justify-center gap-2" aria-hidden="true">
          <span v-for="(r, i) in references" :key="i" class="h-1.5 rounded-full transition-all" :class="i === refIdx ? 'w-5 bg-brand-orange' : 'w-1.5 bg-brand-dark/20'"></span>
        </div>
      </div>
    </section>

    <!-- ══ CTA FINAL ══ -->
    <section class="border-t border-brand-dark/10">
      <div class="container-x py-14 sm:py-28 text-center" v-reveal>
        <h2 class="font-display font-extrabold text-3xl sm:text-5xl tracking-tight text-brand-dark">Un projet ? Parlons-en</h2>
        <p class="mt-5 text-lg text-brand-mid max-w-xl mx-auto">Une démonstration gratuite et sans engagement de 30 minutes suffit à voir ce que PyroVigil peut changer.</p>
        <NuxtLink to="/contact" class="btn btn-primary mt-9">Demander une démonstration</NuxtLink>
      </div>
    </section>
  </div>
</template>

<script setup>
const plus = ref(false)
const pubActif = ref(0)
const refIdx = ref(0)
const suiteIdx = ref(0)
function onSuiteScroll(e) {
  const el = e.target, first = el.firstElementChild
  if (!first) return
  suiteIdx.value = Math.min(2, Math.max(0, Math.round(el.scrollLeft / (first.getBoundingClientRect().width + 12))))
}
function onRefScroll(e) {
  const el = e.target, first = el.firstElementChild
  if (!first) return
  refIdx.value = Math.min(references.length - 1, Math.round(el.scrollLeft / (first.getBoundingClientRect().width + 12)))
}

useSeoMeta({
  title: 'PyroVigil — Protéger ce qui compte face aux feux de forêt',
  ogTitle: 'PyroVigil — Experts DFCI & OLD',
  description: "Bureau d'études spécialisé en défense des forêts contre l'incendie : Obligations Légales de Débroussaillement (OLD), études de « Défendabilité », servitudes DFCI, formations Qualiopi et l'outil PyrOLD.",
  ogDescription: "Bureau d'études DFCI/OLD et organisme de formation Qualiopi. Cartographie, « Défendabilité », servitudes DFCI et l'outil PyrOLD.",
})

// Titre découpé en mots pour la révélation masquée (le segment orange est signalé)
const titreMots = [
  ...'Protéger ce qui compte,'.split(' ').map(w => ({ w })),
  ...'conformité et sécurité face aux feux de forêt.'.split(' ').map(w => ({ w, hl: true })),
]

// Bandeau défilant : domaines d'intervention et savoir-faire
const motsCles = [
  'Obligations de débroussaillement',
  'Cartographie de l\'aléa',
  'Analyse LiDAR',
  'Études DFCI',
  'Formations Qualiopi',
  'CCFF',
  'RCSC',
  '« Défendabilité »',
  'Concertation',
  'Conseil',
  'Volume de biomasse',
  'Aide à la décision',
  'Spatial machine learning & IA',
  'Géomatique',
  'Biodiversité',
  'Ingénierie forestière',
]

const stats = [
  { value: '44', label: 'ans de terrain forestier, dont 25 dédiés à la DFCI' },
  { value: '52', label: 'départements soumis aux OLD couverts', mobileHide: true },
  { value: '+400', label: 'expertises de bâtiments incendiés' },
  { value: '+200 km', label: 'de servitudes DFCI traitées' },
  { value: 'Qualiopi', label: 'organisme de formation certifié', label2: true },
]

// Outils en ligne (liens externes) mis en avant sur l'accueil
const outils = [
  { nom: 'PyrOLD', url: 'https://pyrold.fr', lien: 'pyrold.fr',
    desc: "Cartographie, calcul et suivi des OLD à l'échelle communale — jusqu'à la parcelle." },
  { nom: 'CartOrange CCFF', url: 'https://ccff.alwaysdata.net', lien: 'ccff.alwaysdata.net',
    desc: 'Suivi en temps réel des patrouilles des Comités Communaux Feux de Forêts.' },
]

const prestations = [
  { title: 'Cartographie & calcul des OLD', desc: 'Zonage réglementaire précis parcelle par parcelle, calcul des équidistances, exports exploitables.' },
  { title: 'Études DFCI & risque incendie', desc: 'Diagnostics de « Défendabilité », appui PPRIF, aménagement des interfaces habitat-forêt.' },
  { title: 'Accompagnement des collectivités', desc: 'Contrôles, courriers et mises en demeure, procédure préfectorale historisée.' },
  { title: 'Formations — certifiées Qualiopi', desc: 'Montée en compétence de vos équipes sur les OLD et la DFCI, finançable.' },
]

// Références (réalisations) — reprises de la maquette v21 ; palette = motif discret de la carte
const references = [
  { dom: '« Défendabilité »', ter: 'Var', type: 'Collectivité', year: '2025–2026', palette: ['#F5EFEC', '#FCC2A6', '#E36C08'],
    title: 'Étude de « Défendabilité » — Commune de Grimaud',
    desc: '97 zones analysées, 55,6 km de voies expertisées, plus de 8 200 logements évalués : cartographie complète de la « Défendabilité » communale et priorisation des mises aux normes.' },
  { dom: 'Étude OLD', ter: 'Bouches-du-Rhône', type: 'Grand domaine', year: '2025', palette: ['#EDF6ED', '#AFC0AF', '#376436'],
    title: 'Dossier OLD — AFUL de Pont Royal, Mallemort',
    desc: "Étude complète des obligations de débroussaillement d'un domaine résidentiel et de loisirs de 183 hectares : zonage, superpositions, plans parcellaires et correspondances." },
  { dom: 'Outil numérique', ter: 'Var', type: 'Sécurité civile', year: '2026', palette: ['#EBF2F5', '#ABC0D5', '#375F91'],
    title: 'CartOrange — Application des CCFF du Var',
    desc: 'Application de patrouille mise gratuitement à disposition des Comités Communaux Feux de Forêts du Var pour la saison 2026, avec guide opérationnel dédié.',
    link: 'https://ccff.alwaysdata.net/', linkLabel: 'Ouvrir l\'application' },
  { dom: 'Outil numérique', ter: 'France entière', type: 'Accès public', year: '2026', palette: ['#EBF2F5', '#ABC0D5', '#375F91'],
    title: 'Météo des massifs forestiers',
    desc: 'Application de visualisation de la météo des massifs forestiers partout en France, pour anticiper le risque incendie au quotidien.',
    interne: '/massifs', linkLabel: 'Ouvrir l\'application' },
  { dom: 'Étude OLD', ter: 'Var · B.-du-Rhône', type: 'Collectivités', year: '2025–2026', palette: ['#EDF6ED', '#AFC0AF', '#376436'],
    title: 'Plans communaux OLD — Artigues & Mallemort',
    desc: "Études réglementaires et plans de zonage des obligations légales de débroussaillement à l'échelle communale, avec cartographie parcellaire interactive." },
  { dom: '« Défendabilité »', ter: 'Var', type: 'Particuliers', year: '2025–2026', palette: ['#F5EFEC', '#FCC2A6', '#E36C08'],
    title: 'Défenses de permis de construire',
    desc: "Notes techniques et analyses contradictoires (« Défendabilité », PPRIF, accès DECI) à l'appui de dossiers de permis de construire de particuliers en zone exposée." },
]

const publics = [
  {
    cat: 'Collectivités',
    sub: 'Communes, EPCI & Départements',
    desc: "Pilotez OLD, PIDAF, PAC, PPRIF, RDDECI et « Défendabilité » à l'échelle de votre territoire. Anticipez la mise aux normes des voies d'accès et formez vos équipes techniques, urbanisme et police municipale.",
    tags: 'Plan communal OLD · formation',
    besoins: ['Savoir précisément qui doit débroussailler quoi, parcelle par parcelle', 'Suivre et relancer les propriétaires avec une trace claire', 'Mettre aux normes pistes et voies d\'accès (servitudes DFCI)'],
    offres: [{ t: 'Plan communal de gestion des OLD avec PyrOLD', to: '/pyrold' }, { t: 'Servitudes DFCI', to: '/prestations#domaine-3' }, { t: 'Formation des équipes techniques, urbanisme et police municipale', to: '/formations#catalogue' }],
    cta: { label: 'Demander une démo de PyrOLD', to: '/contact' },
    img: 'Garrigue provençale',
  },
  {
    cat: 'Professionnels',
    sub: 'Gestionnaires de sites complexes',
    desc: 'Syndics, ASL, ASA, AFUL, campings, PRL, parcs de loisirs, bailleurs sociaux, gestionnaires de lignes électriques (basse, moyenne et haute tension), gestionnaires de réseau routier, exploitants de towercos, parcs photovoltaïques ou éoliens : sécurisez vos sites avec une approche multi-volets — OLD, « Défendabilité », environnement, paysage.',
    tags: 'Études complexes · DFCI · appui MOA',
    besoins: ['Mettre en conformité un parc de sites (OLD, « Défendabilité »)', 'Disposer d\'une analyse solide, y compris contradictoire', 'Piloter les travaux et les prestataires'],
    offres: [{ t: 'OLD des opérateurs de réseaux & grands comptes', to: '/prestations#domaine-4' }, { t: 'Assistance à maîtrise d\'ouvrage — travaux OLD', to: '/prestations#domaine-5' }, { t: '« Défendabilité » & plans d\'évacuation des domaines et ERP', to: '/prestations#domaine-8' }],
    cta: { label: 'Voir nos prestations', to: '/prestations#domaine-4' },
    img: "Panache de fumée d'un feu de forêt",
  },
  {
    cat: 'Jardins & espaces verts',
    sub: 'Paysagistes, élagueurs, ETF',
    desc: "Formez-vous aux OLD (Qualiopi, e-learning ou présentiel), certifiez-vous ProCertif et rejoignez le Réseau PYROVIGIL : annuaire client, appui technique et juridique permanent, contrat d'apporteur d'affaires.",
    tags: 'Formations métier · réseau',
    besoins: ['Maîtriser la réglementation OLD pour conseiller vos clients', 'Faire reconnaître votre compétence (ProCertif)', 'Trouver des chantiers et un appui technique et juridique'],
    offres: [{ t: 'Formations OLD Qualiopi, en e-learning ou en présentiel', to: '/formations#catalogue' }, { t: 'Réseau PYROVIGIL : annuaire client et appui permanent', to: '/reseau#candidater' }],
    cta: { label: 'Rejoindre le Réseau', to: '/reseau#candidater' },
    img: '',
  },
  {
    cat: 'Particuliers',
    sub: 'Propriétaires & porteurs de projet',
    desc: "L'OLD protège les personnes, les biens — et la valeur de votre patrimoine : un bien en zonage rouge d'un PPRIF peut perdre une part très importante de sa valeur et se voir interdire extension ou reconstruction, sauf à satisfaire à sa « Défendabilité » réglementaire.",
    tags: 'Étude OLD · diagnostic avant achat',
    besoins: ['Comprendre ce que la loi exige sur votre terrain', 'Sécuriser un achat, une extension ou une reconstruction', 'Savoir par où commencer, et avec qui'],
    offres: [{ t: 'Kit OLD pour savoir quoi débroussailler', to: '/prestations#kit-old' }, { t: 'Diagnostic avant achat', to: '/prestations#domaine-1' }, { t: 'Étude de « Défendabilité » pour votre permis de construire', to: '/prestations#domaine-1' }],
    cta: { label: 'Parler de votre projet', to: '/contact' },
    img: "Boisement en lisière d'habitations",
  },
]

const pyroldFeatures = [
  'Cartographie automatique des OLD',
  'Suivi du débroussaillement & contrôles',
  'Courriers automatisés (LRAR, préfet)',
  'Mode citoyen et exports PDF / Excel / KML',
]
</script>

<style scoped>
.nudge-x { animation: nudge-x 1.4s ease-in-out infinite; }
@keyframes nudge-x { 0%, 100% { transform: translateX(0); } 50% { transform: translateX(5px); } }
@media (prefers-reduced-motion: reduce) { .nudge-x { animation: none; } }
/* Fondu vertical : la carte émerge du fond crème (bord gauche) */
.hero-map-fade {
  background: linear-gradient(to right, #f5f3ee 0%, rgba(245, 243, 238, .75) 35%, rgba(245, 243, 238, 0) 100%);
}
</style>
