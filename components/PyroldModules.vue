<template>
  <div>
    <!-- Intro -->
    <section class="section !pt-10 sm:!pt-12 !pb-8 sm:!pb-10">
      <div class="container-x max-w-3xl" v-reveal>
        <p class="mb-12 pl-5 border-l-2 border-brand-orange text-lg sm:text-xl leading-relaxed text-brand-dark">
          Pour une collectivité, gérer les OLD sur des milliers de parcelles n'est pas simple ! En moyenne, les communes possèdent <strong class="text-brand-orange-deep">{{ parcellesParCommune }}</strong> parcelles : autant de propriétaires à identifier, informer et relancer.
        </p>
        <p class="eyebrow mb-3">— Notre réponse</p>
        <h2 class="h-section">Neuf modules pour piloter vos OLD, du bureau au terrain — et jusqu'au citoyen</h2>
        <p class="mt-5 text-brand-mid leading-relaxed">
          PyrOLD.fr calcule et cartographie les OLD en compatibilité avec les
          arrêtés préfectoraux en vigueur — puis vous donne les outils pour agir : courriers, pré-diagnostic de conformité, photos géolocalisées, information des citoyens.
        </p>
      </div>
    </section>

    <!-- Navigation sticky des modules -->
    <nav class="sticky top-16 sm:top-20 lg:top-24 z-30 bg-white/85 backdrop-blur border-y border-brand-dark/10 relative">
      <!-- flèches + dégradés : visibles seulement quand la barre déborde, à toutes les largeurs -->
      <button v-show="canLeft" type="button" aria-label="Modules précédents" @click="scrollBar(-1)"
        class="absolute inset-y-0 left-0 z-10 w-12 flex items-center justify-start pl-2 bg-gradient-to-r from-white via-white/90 to-transparent text-brand-orange-deep">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 5l-7 7 7 7"/></svg>
      </button>
      <button v-show="canRight" type="button" aria-label="Modules suivants" @click="scrollBar(1)"
        class="absolute inset-y-0 right-0 z-10 w-14 flex items-center justify-end pr-2 bg-gradient-to-l from-white via-white/90 to-transparent text-brand-orange-deep">
        <svg class="w-5 h-5 animate-pulse" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
      </button>
      <div ref="navEl" class="container-x flex gap-1.5 overflow-x-auto no-scrollbar py-3 scroll-smooth" @scroll.passive="majBarre">
        <button v-for="m in nav" :key="m.id" type="button" :data-nav="m.id" @click="scrollTo(m.id)"
          class="flex-none px-3.5 py-1.5 rounded-full font-mono text-[11px] uppercase tracking-wider transition whitespace-nowrap"
          :class="active === m.id ? 'bg-brand-orange text-white' : 'text-brand-mid hover:text-brand-dark hover:bg-brand-cream'">
          <span class="opacity-60">{{ m.num }}</span> · {{ m.short }}
        </button>
      </div>
    </nav>

    <!-- 01 · MODE CARTE -->
    <section id="carte" class="section overflow-hidden">
      <div class="container-x grid lg:grid-cols-12 gap-5 lg:gap-16 items-center">
        <div class="lg:col-span-5 max-lg:contents" v-reveal>
          <div class="max-lg:order-1"><p class="eyebrow mb-3">01 — Mode Carte</p>
          <h3 class="h-section">Visualiser d'un coup d'œil les OLD communales</h3>
          </div>
          <button type="button" class="md:hidden max-lg:order-3 link-arrow justify-self-start" @click="open.carte = !open.carte">{{ open.carte ? 'Masquer les fonctionnalités' : 'Voir les fonctionnalités' }}</button>
          <ul class="mt-7 space-y-3.5" :class="open.carte ? 'max-lg:order-3' : 'max-md:hidden max-lg:order-3'">
            <li v-for="p in carte.points" :key="p" class="flex items-start gap-3 text-brand-dark leading-relaxed">
              <span class="mt-2 w-1.5 h-1.5 rounded-full bg-brand-orange flex-none"></span>{{ p }}
            </li>
          </ul>
          <div class="besoin max-lg:order-4 max-lg:!mt-0"><p class="besoin-t">Réponse au besoin métier</p><ul class="space-y-2">
            <li v-for="b in carte.besoin" :key="b" class="flex gap-2 text-brand-dark leading-relaxed"><span class="text-brand-forest-deep">→</span>{{ b }}</li>
          </ul></div>
        </div>
        <div class="lg:col-span-7 lg:-mr-8 max-lg:order-2" v-reveal="100">
          <div class="rounded-lg overflow-hidden border border-brand-dark/15 shadow-2xl">
            <div class="chrome"><span></span><span></span><span></span><span class="ml-3 font-mono text-[10px] text-white/40">pyrold.fr</span></div>
            <img :src="asset('/img/pyrold-showcase-1.webp')" alt="PyrOLD — carte des OLD communales de Cuers"
              loading="lazy" decoding="async" class="w-full block" />
          </div>
        </div>
      </div>
    </section>

    <!-- 02 · MODE PARCELLE (schéma interactif : équidistances) -->
    <section id="parcelle" class="section bg-brand-cream/50 border-y border-brand-dark/10">
      <div class="container-x grid lg:grid-cols-2 gap-5 lg:gap-16 items-center">
        <div class="lg:order-last max-lg:contents" v-reveal="100">
          <div class="max-lg:order-1"><p class="eyebrow mb-3">02 — Mode Parcelle</p>
          <h3 class="h-section">Analyser les OLD d'une parcelle génératrice</h3>
          </div>
          <button type="button" class="md:hidden max-lg:order-3 link-arrow justify-self-start" @click="open.parcelle = !open.parcelle">{{ open.parcelle ? 'Masquer les fonctionnalités' : 'Voir les fonctionnalités' }}</button>
          <ul class="mt-7 space-y-3.5" :class="open.parcelle ? 'max-lg:order-3' : 'max-md:hidden max-lg:order-3'">
            <li v-for="p in parcelle.points" :key="p" class="flex items-start gap-3 text-brand-dark leading-relaxed">
              <span class="mt-2 w-1.5 h-1.5 rounded-full bg-brand-orange flex-none"></span>{{ p }}
            </li>
          </ul>
          <div class="besoin max-lg:order-4 max-lg:!mt-0"><p class="besoin-t">Réponse au besoin métier</p><ul class="space-y-2">
            <li v-for="b in parcelle.besoin" :key="b" class="flex gap-2 text-brand-dark leading-relaxed"><span class="text-brand-forest-deep">→</span>{{ b }}</li>
          </ul></div>
        </div>
        <!-- Schéma des équidistances OLD (illustration, fondu sur les bords) -->
        <div class="max-lg:order-2" v-reveal>
          <img :src="asset('/img/pyrold-parcelle-schema.svg')"
            alt="Schéma des équidistances : plusieurs installations génératrices et leurs zones OLD de 50 m se recouvrant sur les parcelles tierces"
            loading="lazy" decoding="async" class="w-full pyrold-parc-img" />
          <p class="mt-1 text-sm text-brand-mid leading-relaxed max-w-md">
            Les parcelles apparaissent en contours noirs. Chaque installation (en jaune) génère une zone OLD de 50 m ; leurs recouvrements identifient les parcelles tierces impactées.
          </p>
        </div>
      </div>
    </section>

    <!-- 03 · MODE DASHBOARD (image scrollable) -->
    <section id="dashboard" class="section overflow-hidden">
      <div class="container-x grid lg:grid-cols-12 gap-5 lg:gap-16 items-center">
        <div class="lg:col-span-5 max-lg:contents" v-reveal>
          <div class="max-lg:order-1"><p class="eyebrow mb-3">03 — Mode Dashboard</p>
          <h3 class="h-section">Piloter le débroussaillement à l'échelle communale</h3>
          </div>
          <button type="button" class="md:hidden max-lg:order-3 link-arrow justify-self-start" @click="open.dashboard = !open.dashboard">{{ open.dashboard ? 'Masquer les fonctionnalités' : 'Voir les fonctionnalités' }}</button>
          <ul class="mt-7 space-y-3.5" :class="open.dashboard ? 'max-lg:order-3' : 'max-md:hidden max-lg:order-3'">
            <li v-for="p in dashboard.points" :key="p" class="flex items-start gap-3 text-brand-dark leading-relaxed">
              <span class="mt-2 w-1.5 h-1.5 rounded-full bg-brand-orange flex-none"></span>{{ p }}
            </li>
          </ul>
          <div class="besoin max-lg:order-4 max-lg:!mt-0"><p class="besoin-t">Réponse au besoin métier</p><ul class="space-y-2">
            <li v-for="b in dashboard.besoin" :key="b" class="flex gap-2 text-brand-dark leading-relaxed"><span class="text-brand-forest-deep">→</span>{{ b }}</li>
          </ul></div>
        </div>
        <div class="lg:col-span-7 lg:-mr-8 max-lg:order-2" v-reveal="100">
          <div class="rounded-lg overflow-hidden border border-brand-dark/15 shadow-2xl">
            <div class="chrome"><span></span><span></span><span></span><span class="ml-3 font-mono text-[10px] text-white/40">pyrold.fr</span></div>
            <div class="relative">
              <div class="h-[380px] sm:h-[460px] overflow-y-auto thin-scroll" @scroll="dashScrolled = true">
                <img :src="asset('/img/pyrold-dashboard-full.webp')" alt="PyrOLD — tableau de bord complet d'une commune"
                  loading="lazy" decoding="async" class="w-full block" />
              </div>
              <div v-show="!dashScrolled" class="pointer-events-none absolute inset-x-0 bottom-0 h-24 max-md:h-28 bg-gradient-to-t from-white via-white/85 to-transparent flex items-end justify-center pb-3">
                <span class="font-mono text-[11px] max-md:text-[13px] max-md:font-semibold text-brand-mid max-md:text-brand-orange inline-flex items-center gap-2 px-3 py-1 max-md:px-4 max-md:py-2 rounded-full bg-white/95 border border-brand-dark/10 max-md:border-brand-orange/40 shadow-sm max-md:shadow-md scroll-hint">
                  <svg class="w-3.5 h-3.5 max-md:w-4 max-md:h-4 scroll-arrow" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 14l-7 7m0 0l-7-7m7 7V3"/></svg>
                  <span class="md:hidden">Faites défiler le tableau de bord</span><span class="max-md:hidden">faites défiler</span>
                </span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- PREUVE PAR L'EXEMPLE — VELAUX -->
    <section id="velaux-band" class="section bg-brand-dark text-white">
      <div class="container-x">
        <div v-reveal class="max-w-3xl">
          <p class="eyebrow mb-3 !text-brand-orange-bright">— Preuve par l'exemple</p>
          <h2 class="font-display font-extrabold text-3xl sm:text-[2.6rem] leading-[1.1] tracking-tight">
            Velaux (13) — toute la commune analysée
          </h2>
        </div>
        <div class="mt-12 grid lg:grid-cols-3 gap-10 items-center">
          <div class="lg:col-span-2 grid grid-cols-2 sm:grid-cols-3 gap-px bg-white/10 border border-white/10">
            <div v-for="s in velauxStats" :key="s.label" class="bg-brand-dark p-6">
              <p class="font-display font-extrabold text-2xl lg:text-3xl tracking-tight text-brand-orange-bright">{{ s.value }}</p>
              <p class="mt-1.5 text-sm text-white/60 leading-snug whitespace-pre-line">{{ s.label }}</p>
            </div>
          </div>
          <figure class="flex flex-col items-center">
            <svg viewBox="0 0 120 120" class="w-40 h-40 -rotate-90">
              <circle cx="60" cy="60" r="52" fill="none" stroke="#ffffff" stroke-opacity="0.1" stroke-width="14" />
              <circle cx="60" cy="60" r="52" fill="none" stroke="#2E9E3A" stroke-width="14" :stroke-dasharray="`${0.70 * circ} ${circ}`" />
              <circle cx="60" cy="60" r="52" fill="none" stroke="#E8651A" stroke-width="14" :stroke-dasharray="`${0.15 * circ} ${circ}`" :stroke-dashoffset="`${-0.70 * circ}`" />
              <circle cx="60" cy="60" r="52" fill="none" stroke="#8a94a3" stroke-width="14" :stroke-dasharray="`${0.15 * circ} ${circ}`" :stroke-dashoffset="`${-0.85 * circ}`" />
            </svg>
            <figcaption class="mt-5 space-y-1.5 font-mono text-[11px]">
              <p class="flex items-center gap-2"><span class="w-2.5 h-2.5 rounded-sm" style="background:#2E9E3A"></span>Réalisé — 70 %</p>
              <p class="flex items-center gap-2"><span class="w-2.5 h-2.5 rounded-sm" style="background:#E8651A"></span>En cours — 15 %</p>
              <p class="flex items-center gap-2"><span class="w-2.5 h-2.5 rounded-sm" style="background:#8a94a3"></span>À faire — 15 %</p>
            </figcaption>
          </figure>
        </div>
      </div>
    </section>

    <!-- 04 · PRÉ-DIAGNOSTIC DE CONFORMITÉ -->
    <section id="prediagnostic" class="section bg-brand-cream/50 border-y border-brand-dark/10 overflow-hidden">
      <div class="container-x grid lg:grid-cols-12 gap-5 lg:gap-16 items-center">
        <div class="lg:col-span-5 max-lg:contents" v-reveal>
          <div class="max-lg:order-1"><p class="eyebrow mb-3">04 — Pré-diagnostic de conformité</p>
          <h3 class="h-section">Des milliers de parcelles à contrôler, par où commencer ?</h3>
          <p class="mt-4 text-lg font-semibold text-brand-orange-deep leading-snug">Savoir où contrôler en premier, depuis le ciel</p>
          </div>
          <button type="button" class="md:hidden max-lg:order-3 link-arrow justify-self-start" @click="open.prediagnostic = !open.prediagnostic">{{ open.prediagnostic ? 'Masquer les fonctionnalités' : 'Voir les fonctionnalités' }}</button>
          <ul class="mt-7 space-y-3.5" :class="open.prediagnostic ? 'max-lg:order-3' : 'max-md:hidden max-lg:order-3'">
            <li v-for="p in prediag.points" :key="p" class="flex items-start gap-3 text-brand-dark leading-relaxed">
              <span class="mt-2 w-1.5 h-1.5 rounded-full bg-brand-orange flex-none"></span>{{ p }}
            </li>
          </ul>
          <div class="besoin max-lg:order-4 max-lg:!mt-0"><p class="besoin-t">Réponse au besoin métier</p><ul class="space-y-2">
            <li v-for="b in prediag.besoin" :key="b" class="flex gap-2 text-brand-dark leading-relaxed"><span class="text-brand-forest-deep">→</span>{{ b }}</li>
          </ul></div>
          <p class="mt-5 font-mono text-[11px] text-brand-mid max-lg:order-5 max-lg:!mt-0">Indicatif : un contrôle sur place reste nécessaire pour constater la conformité.</p>
        </div>
        <div class="lg:col-span-7 max-lg:order-2" v-reveal="100">
          <div class="rounded-lg border border-brand-dark/15 shadow-xl bg-white overflow-hidden">
            <div class="chrome"><span></span><span></span><span></span><span class="ml-3 font-mono text-[10px] text-white/40">pyrold.fr</span></div>
            <img :src="asset('/img/pyrold-prediagnostic.webp')" alt="Carte PyrOLD : zones OLD colorées selon l'écart apparent à la conformité, parcelle C 3014 à 64 % d'écart apparent"
              loading="lazy" decoding="async" class="w-full h-56 sm:h-64 block object-cover object-[50%_35%]" />
          <div class="p-6 sm:p-8">
            <p class="font-mono text-[11px] uppercase tracking-wider text-brand-mid">Écart apparent à la conformité — par parcelle</p>
            <div class="mt-5 flex h-9 rounded overflow-hidden">
              <span v-for="k in classesPrediag" :key="k.c" class="flex-1" :style="{ background: k.c }"></span>
            </div>
            <div class="mt-2 flex justify-between font-mono text-[11px] text-brand-mid">
              <span>{{ classesPrediag[0].l }}</span><span>{{ classesPrediag[4].l }}</span>
            </div>
            <div class="mt-7 grid sm:grid-cols-3 gap-4">
              <div class="border-t-2 border-brand-orange pt-3"><p class="font-display font-bold text-brand-dark">5 classes</p><p class="mt-1 text-sm text-brand-mid leading-relaxed">d'effectifs égaux, propres à chaque commune.</p></div>
              <div class="border-t-2 border-brand-orange pt-3"><p class="font-display font-bold text-brand-dark">Strate arborée</p><p class="mt-1 text-sm text-brand-mid leading-relaxed">analysée sur images satellite SPOT 6/7.</p></div>
              <div class="border-t-2 border-brand-orange pt-3"><p class="font-display font-bold text-brand-dark">Liste priorisée</p><p class="mt-1 text-sm text-brand-mid leading-relaxed">des parcelles à contrôler, du plus au moins éloigné.</p></div>
            </div>
          </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 05 · TERRAIN -->
    <section id="terrain" class="section">
      <div class="container-x grid lg:grid-cols-2 gap-5 lg:gap-16 items-center">
        <div class="flex justify-center max-lg:order-2 lg:order-first" v-reveal="100">
          <PhoneCarousel :slides="terrainSlides" />
        </div>
        <div class="max-lg:contents" v-reveal>
          <div class="max-lg:order-1">          <p class="eyebrow mb-3">05 — Terrain (mobile &amp; tablette)</p>
          <h3 class="h-section">Des relevés de terrain, sans ressaisie</h3>
          </div>
          <button type="button" class="md:hidden max-lg:order-3 link-arrow justify-self-start" @click="open.terrain = !open.terrain">{{ open.terrain ? 'Masquer les fonctionnalités' : 'Voir les fonctionnalités' }}</button>
          <ul class="mt-7 space-y-3.5" :class="open.terrain ? 'max-lg:order-3' : 'max-md:hidden max-lg:order-3'">
            <li v-for="p in terrain.points" :key="p" class="flex items-start gap-3 text-brand-dark leading-relaxed">
              <span class="mt-2 w-1.5 h-1.5 rounded-full bg-brand-orange flex-none"></span>{{ p }}
            </li>
          </ul>
          <div class="besoin max-lg:order-4 max-lg:!mt-0"><p class="besoin-t">Réponse au besoin métier</p><ul class="space-y-2">
            <li v-for="b in terrain.besoin" :key="b" class="flex gap-2 text-brand-dark leading-relaxed"><span class="text-brand-forest-deep">→</span>{{ b }}</li>
          </ul></div>
        </div>
      </div>
    </section>

    <!-- 06 · FICHES PDF -->
    <section id="fiches" class="section border-t border-brand-dark/10 overflow-hidden">
      <div class="container-x grid lg:grid-cols-12 gap-5 lg:gap-16 items-center">
        <div class="max-lg:contents lg:col-span-5" v-reveal>
          <div class="max-lg:order-1">          <p class="eyebrow mb-3">06 — Fiches PDF</p>
          <h3 class="h-section">Une fiche pour chaque parcelle</h3>
          </div>
          <button type="button" class="md:hidden max-lg:order-3 link-arrow justify-self-start" @click="open.fiches = !open.fiches">{{ open.fiches ? 'Masquer les fonctionnalités' : 'Voir les fonctionnalités' }}</button>
          <ul class="mt-7 space-y-3.5" :class="open.fiches ? 'max-lg:order-3' : 'max-md:hidden max-lg:order-3'">
            <li v-for="p in fiches.points" :key="p" class="flex items-start gap-3 text-brand-dark leading-relaxed">
              <span class="mt-2 w-1.5 h-1.5 rounded-full bg-brand-orange flex-none"></span>{{ p }}
            </li>
          </ul>
          <div class="besoin max-lg:order-4 max-lg:!mt-0"><p class="besoin-t">Réponse au besoin métier</p><ul class="space-y-2">
            <li v-for="b in fiches.besoin" :key="b" class="flex gap-2 text-brand-dark leading-relaxed"><span class="text-brand-forest-deep">→</span>{{ b }}</li>
          </ul></div>
          <a :href="asset('/docs/Fiche_OLD_83049_AE_0199.pdf')" target="_blank" rel="noopener" class="btn btn-ghost mt-8 max-lg:mt-0 max-lg:order-5 justify-self-start inline-flex items-center gap-2">
            Ouvrir la fiche exemple (PDF)
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-width="2" d="M7 17L17 7M17 7H9m8 0v8"/></svg>
          </a>
        </div>
        <div class="lg:col-span-7 lg:-mr-8 max-lg:order-2" v-reveal="100">
          <div class="rounded-lg overflow-hidden border border-brand-dark/15 shadow-2xl bg-white">
            <div class="chrome"><span></span><span></span><span></span><span class="ml-3 font-mono text-[10px] text-white/40">Fiche_OLD_83049_AE_0199.pdf</span></div>
            <div class="relative">
              <iframe :src="asset('/docs/Fiche_OLD_83049_AE_0199.pdf') + '#toolbar=0&view=FitH'" title="Fiche OLD — exemple (parcelle de Cuers)"
                class="hidden md:block w-full h-[560px] bg-white"></iframe>
              <a :href="asset('/docs/Fiche_OLD_83049_AE_0199.pdf')" target="_blank" rel="noopener" class="md:hidden block relative" aria-label="Ouvrir la fiche PDF">
                <img :src="asset('/img/pyrold-fiche-apercu.webp')" alt="Fiche OLD — exemple (parcelle de Cuers)" loading="lazy" class="w-full h-auto block" />
                <span class="absolute inset-x-0 bottom-3 flex justify-center"><span class="btn btn-primary !py-2 !px-4 text-sm shadow-lg">Ouvrir la fiche PDF</span></span>
              </a>
              <div class="hidden md:flex pointer-events-none absolute inset-x-0 bottom-0 h-14 bg-gradient-to-t from-white via-white/85 to-transparent items-end justify-center pb-2.5">
                <span class="font-mono text-[11px] text-brand-mid inline-flex items-center gap-1.5 scroll-hint">
                  <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 14l-7 7m0 0l-7-7m7 7V3"/></svg>
                  faites défiler la fiche (2 pages)
                </span>
              </div>
            </div>
          </div>
          <p class="mt-3 text-center font-mono text-[11px] text-brand-mid sm:hidden">Sur mobile : utilisez « Ouvrir la fiche exemple (PDF) ».</p>
        </div>
      </div>
    </section>

    <!-- 07 · MODULE COURRIERS -->
    <section id="courriers" class="section bg-brand-cream/50 border-y border-brand-dark/10 overflow-hidden">
      <div class="container-x">
        <div class="grid lg:grid-cols-12 gap-5 lg:gap-16 items-center">
          <div class="max-lg:contents lg:col-span-5" v-reveal>
          <div class="max-lg:order-1">            <p class="eyebrow mb-3">07 — Module Courriers</p>
            <h3 class="h-section">De la génération du courrier au suivi de la procédure</h3>
            <p class="mt-4 text-brand-mid leading-relaxed">
              L'OLD sur les fonds d'autrui impose une procédure écrite formalisée. PyrOLD la génère et la pilote de bout en bout.
            </p>
          </div>
            <button type="button" class="md:hidden max-lg:order-3 link-arrow justify-self-start" @click="open.courriers = !open.courriers">{{ open.courriers ? 'Masquer les fonctionnalités' : 'Voir les fonctionnalités' }}</button>
          <ul class="mt-6 space-y-3.5" :class="open.courriers ? 'max-lg:order-3' : 'max-md:hidden max-lg:order-3'">
              <li v-for="p in courriers.points" :key="p" class="flex items-start gap-3 text-brand-dark leading-relaxed">
                <span class="mt-2 w-1.5 h-1.5 rounded-full bg-brand-orange flex-none"></span>{{ p }}
              </li>
            </ul>
            <div class="besoin max-lg:order-4 max-lg:!mt-0"><p class="besoin-t">Réponse au besoin métier</p><ul class="space-y-2">
              <li v-for="b in courriers.besoin" :key="b" class="flex gap-2 text-brand-dark leading-relaxed"><span class="text-brand-forest-deep">→</span>{{ b }}</li>
            </ul></div>
          </div>
          <div class="lg:col-span-7 lg:-mr-8 max-lg:order-2" v-reveal="100">
            <ImageCarousel :slides="courrierSlides" aspect="aspect-[2000/1024]" />
          </div>
        </div>

        <!-- Frise chronologique : courriers et contrôles (même chaîne que la fiche parcelle de PyrOLD) -->
        <div class="mt-16" v-reveal>
          <p class="font-mono text-[11px] uppercase tracking-wider text-brand-mid mb-6">Courriers et contrôles, étape par étape</p>
          <div class="max-w-3xl mb-5 flex flex-wrap items-center justify-between gap-3 text-sm text-brand-mid">
            <p>Essayez : générez, marquez « envoyé », et la procédure avance d'elle-même.</p>
            <button type="button" class="font-mono text-[11px] uppercase tracking-wider text-brand-orange-deep hover:underline" @click="reinit">Recommencer</button>
          </div>
          <ol class="relative max-w-3xl">
            <li v-for="(e, i) in chaine" :key="e.titre" class="relative pl-14 pb-6 last:pb-0">
              <span v-if="i < chaine.length - 1" class="absolute left-[15px] top-8 bottom-0 w-0.5 transition-colors" :class="fait(i) ? 'bg-brand-forest' : 'bg-brand-dark/15'"></span>
              <!-- pastille : verte = faite, orange = en cours, creuse = à venir -->
              <button type="button" class="absolute left-0 top-0 w-8 h-8 rounded-full flex items-center justify-center transition hover:scale-110 hover:ring-4 hover:ring-brand-orange/25 focus-visible:ring-4 focus-visible:ring-brand-orange/40 outline-none"
                :class="fait(i) ? 'bg-brand-forest' : (i === courante ? 'bg-brand-orange' : 'bg-white border-2 border-brand-dark/20')"
                :aria-label="(ouvert === i ? 'Replier : ' : 'Ouvrir : ') + e.titre" :aria-expanded="ouvert === i" @click="choisir(i)">
                <svg v-if="fait(i)" class="w-4 h-4 text-white" fill="none" stroke="currentColor" stroke-width="3" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/></svg>
                <span v-else-if="i === courante" class="w-2.5 h-2.5 rounded-full bg-white"></span>
              </button>
              <button type="button" class="w-full text-left rounded-lg -mx-2 px-2 py-1 hover:bg-brand-cream transition focus-visible:ring-2 focus-visible:ring-brand-orange outline-none"
                :aria-expanded="ouvert === i" @click="choisir(i)">
                <span class="flex flex-wrap items-center gap-x-3 gap-y-1.5">
                  <span class="font-display text-lg leading-tight" :class="i === courante ? 'font-bold text-brand-dark' : (fait(i) ? 'font-semibold text-brand-dark' : 'font-semibold text-brand-dark/60')">{{ e.titre }}</span>
                  <span class="px-2.5 py-0.5 rounded font-mono text-[11px] font-semibold" :class="tagCls[e.tag]">{{ e.tag }}</span>
                  <span v-if="e.courrier" class="font-mono text-[11px] text-brand-mid">{{ nbEnvoyes(i) }} / {{ proprietairesExemple.length }} envoyé{{ nbEnvoyes(i) > 1 ? 's' : '' }}</span>
                  <svg class="w-4 h-4 text-brand-mid ml-auto transition-transform" :class="ouvert === i ? 'rotate-180' : ''" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                </span>
                <span v-if="e.info" class="block mt-1.5 text-brand-mid leading-relaxed">{{ e.info }}</span>
              </button>

              <!-- Détail de l'étape -->
              <div v-if="ouvert === i" class="mt-3 space-y-3">
                <p v-if="e.aide" class="text-sm text-brand-mid leading-relaxed">{{ e.aide }}</p>
                <dl v-if="e.champs" class="grid sm:grid-cols-2 gap-3">
                  <div v-for="c in e.champs" :key="c[0]" class="border border-brand-dark/10 rounded-lg bg-white px-4 py-2.5">
                    <dt class="font-mono text-[10px] uppercase tracking-wider text-brand-mid">{{ c[0] }}</dt>
                    <dd class="mt-0.5 text-sm text-brand-dark">{{ c[1] }}</dd>
                  </div>
                </dl>
                <template v-if="e.courrier">
                  <span class="inline-block border border-brand-dark/15 rounded-lg px-4 py-2 text-sm text-brand-dark bg-white">Générer : {{ e.courrier }} (.docx)</span>
                  <div v-for="(o, k) in proprietairesExemple" :key="o.nom" class="flex flex-wrap items-center justify-between gap-3 border border-brand-dark/10 rounded-lg bg-white px-4 py-3">
                    <div>
                      <p class="text-sm text-brand-dark"><span class="font-semibold">{{ o.nom }}</span> — {{ o.role }}</p>
                      <span class="mt-2 inline-flex items-center gap-2 border-2 rounded-lg px-3 py-1.5 text-sm font-semibold transition-colors"
                        :class="envoye[i][k] ? 'border-brand-forest bg-brand-forest/10 text-brand-forest-deep' : 'border-brand-dark/20 text-brand-dark'">
                        {{ envoye[i][k] ? 'Envoyé' : 'À envoyer' }}
                      </span>
                    </div>
                    <div class="flex gap-2">
                      <span class="border border-brand-dark/15 rounded-lg px-3 py-1.5 text-sm text-brand-dark">Télécharger</span>
                      <button type="button" class="rounded-lg px-3 py-1.5 text-sm font-semibold transition"
                        :class="envoye[i][k] ? 'border border-brand-dark/15 text-brand-mid hover:text-brand-dark' : 'bg-brand-orange text-white hover:bg-brand-orange-deep'"
                        @click="basculer(i, k)">{{ envoye[i][k] ? 'Annuler' : 'Marquer envoyé' }}</button>
                    </div>
                  </div>
                  <p class="font-mono text-[11px] text-brand-mid">Exemple illustratif — propriétaires fictifs.</p>
                </template>
                <template v-else>
                  <button type="button" class="rounded-lg px-4 py-2 text-sm font-semibold transition"
                    :class="valide[i] ? 'border border-brand-dark/15 text-brand-mid hover:text-brand-dark' : 'bg-brand-orange text-white hover:bg-brand-orange-deep'"
                    @click="basculerValidation(i)">{{ valide[i] ? 'Annuler la validation' : 'Valider cette étape' }}</button>
                </template>
              </div>
            </li>
          </ol>

          <!-- Alertes de délai -->
          <div class="mt-5 grid sm:grid-cols-2 gap-3">
            <div v-for="a in alertes" :key="a" class="flex items-center gap-2.5 bg-brand-orange/5 border border-dashed border-brand-orange/40 rounded-md px-4 py-3">
              <svg class="w-4 h-4 text-brand-orange flex-none" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path stroke-linecap="round" d="M12 8v4l2.5 1.5"/></svg>
              <p class="font-mono text-[11px] text-brand-dark">{{ a }}</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 08 · PHOTOS GÉOLOCALISÉES -->
    <section id="photos" class="section border-t border-brand-dark/10 overflow-hidden">
      <div class="container-x grid lg:grid-cols-12 gap-5 lg:gap-16 items-center">
        <div class="lg:col-span-7 max-lg:order-2 lg:order-first" v-reveal="100">
          <div class="flex flex-col sm:flex-row sm:items-center gap-6">
            <!-- Même photo prise et consultée sur smartphone (à gauche du PC, sans superposition) -->
            <div class="flex-none mx-auto sm:mx-0 w-40 lg:w-44 rounded-[1.6rem] border-[5px] border-brand-dark shadow-2xl overflow-hidden bg-brand-dark">
              <img :src="asset('/img/pyrold-photo-terrain-mobile.webp')" alt="PyrOLD sur smartphone : la fiche d'une photo terrain géolocalisée"
                loading="lazy" decoding="async" class="w-full block" />
            </div>
            <!-- Liaison téléphone → cloud → ordinateur : la photo est synchronisée en temps réel -->
            <div class="hidden sm:flex flex-none w-[4.5rem] lg:w-20 flex-col items-center text-center text-brand-orange-deep" aria-label="La photo est envoyée sur le cloud et retrouvée en temps réel sur l'ordinateur">
              <svg class="w-9 h-9" fill="none" stroke="currentColor" stroke-width="1.7" viewBox="0 0 24 24" aria-hidden="true"><path stroke-linecap="round" stroke-linejoin="round" d="M7 18a4 4 0 01-.6-7.96A5.5 5.5 0 0117 8.5a4.75 4.75 0 01.5 9.5H7z"/><path stroke-linecap="round" stroke-linejoin="round" d="M12 16v-4m0 0l-1.8 1.8M12 12l1.8 1.8"/></svg>
              <svg class="w-full h-5 mt-1" viewBox="0 0 80 20" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><path stroke-linecap="round" stroke-dasharray="3 5" d="M2 10h62"/><path stroke-linecap="round" stroke-linejoin="round" d="M60 3l12 7-12 7"/></svg>
              <span class="mt-1.5 font-mono text-[10px] uppercase tracking-wider leading-tight">Envoyée sur le cloud</span>
              <span class="mt-1 inline-flex items-center gap-1 font-mono text-[10px] uppercase tracking-wider leading-tight text-brand-mid"><span class="relative flex w-1.5 h-1.5"><span class="absolute inset-0 rounded-full bg-brand-orange animate-ping opacity-60"></span><span class="relative w-1.5 h-1.5 rounded-full bg-brand-orange"></span></span>temps réel</span>
            </div>
            <div class="hidden sm:block min-w-0 flex-1 rounded-lg border border-brand-dark/15 shadow-xl bg-white overflow-hidden">
              <div class="chrome"><span></span><span></span><span></span><span class="ml-3 font-mono text-[10px] text-white/40">pyrold.fr</span></div>
              <img :src="asset('/img/pyrold-photo-terrain.webp')" alt="PyrOLD sur ordinateur : une photo terrain géolocalisée sur la carte, avec sa date, son auteur et son commentaire"
                loading="lazy" decoding="async" class="w-full block" />
              <p class="px-5 py-3 font-mono text-[11px] text-brand-mid border-t border-brand-dark/10">Exemple réel (démo de Cuers) — la photo est rattachée à sa position sur la carte, avec date, auteur et commentaire.</p>
            </div>
          </div>
        </div>
        <div class="max-lg:contents lg:col-span-5" v-reveal>
          <div class="max-lg:order-1">          <p class="eyebrow mb-3">08 — Photos géolocalisées</p>
          <h3 class="h-section">Photo datée, photo localisée : la preuve est prise sur place</h3>
          </div>
          <button type="button" class="md:hidden max-lg:order-3 link-arrow justify-self-start" @click="open.photos = !open.photos">{{ open.photos ? 'Masquer les fonctionnalités' : 'Voir les fonctionnalités' }}</button>
          <ul class="mt-7 space-y-3.5" :class="open.photos ? 'max-lg:order-3' : 'max-md:hidden max-lg:order-3'">
            <li v-for="p in photos.points" :key="p" class="flex items-start gap-3 text-brand-dark leading-relaxed">
              <span class="mt-2 w-1.5 h-1.5 rounded-full bg-brand-orange flex-none"></span>{{ p }}
            </li>
          </ul>
          <div class="besoin max-lg:order-4 max-lg:!mt-0"><p class="besoin-t">Réponse au besoin métier</p><ul class="space-y-2">
            <li v-for="b in photos.besoin" :key="b" class="flex gap-2 text-brand-dark leading-relaxed"><span class="text-brand-forest-deep">→</span>{{ b }}</li>
          </ul></div>
        </div>
      </div>
    </section>

    <!-- 09 · MODE CITOYEN -->
    <section id="citoyen" class="section overflow-hidden">
      <div class="container-x">
        <div class="grid lg:grid-cols-12 gap-5 lg:gap-16 items-start">
          <div class="max-lg:contents lg:col-span-5" v-reveal>
          <div class="max-lg:order-1">            <p class="eyebrow mb-3">09 — Mode citoyen</p>
            <h3 class="h-section">Les habitants consultent leurs OLD</h3>
          </div>
            <button type="button" class="md:hidden max-lg:order-3 link-arrow justify-self-start" @click="open.citoyen = !open.citoyen">{{ open.citoyen ? 'Masquer les fonctionnalités' : 'Voir les fonctionnalités' }}</button>
          <ul class="mt-7 space-y-3.5" :class="open.citoyen ? 'max-lg:order-3' : 'max-md:hidden max-lg:order-3'">
              <li v-for="p in citoyen.points" :key="p" class="flex items-start gap-3 text-brand-dark leading-relaxed">
                <span class="mt-2 w-1.5 h-1.5 rounded-full bg-brand-orange flex-none"></span>{{ p }}
              </li>
            </ul>
            <div class="mt-7 max-lg:order-4 max-lg:!mt-0 border-l-2 border-brand-orange bg-brand-orange/5 px-5 py-4">
              <p class="font-display font-bold text-brand-dark">On mesure les connexions des citoyens</p>
              <p class="mt-1.5 text-brand-mid leading-relaxed">Les consultations en mode citoyen sont comptabilisées : vous savez si les habitants se saisissent de la démarche, et vous pouvez adapter votre communication.</p>
            </div>
            <div class="besoin max-lg:order-4 max-lg:!mt-0"><p class="besoin-t">Réponse au besoin métier</p><ul class="space-y-2">
              <li v-for="b in citoyen.besoin" :key="b" class="flex gap-2 text-brand-dark leading-relaxed"><span class="text-brand-forest-deep">→</span>{{ b }}</li>
            </ul></div>
          </div>
          <div class="lg:col-span-7 space-y-8 max-lg:order-2" v-reveal="100">
          <div class="grid sm:grid-cols-3 gap-px bg-brand-dark/10 border border-brand-dark/10">
            <div v-for="e in etapesCitoyen" :key="e.n" class="bg-white p-6">
              <span class="idx">{{ e.n.padStart(2, '0') }}</span>
              <h4 class="mt-3 font-display font-bold text-brand-dark">{{ e.t }}</h4>
              <p class="mt-2 text-sm text-brand-mid leading-relaxed">{{ e.d }}</p>
            </div>
          </div>

          <!-- Connexions des habitants par jour (illustration, sans valeurs) -->
          <div class="rounded-lg border border-brand-dark/15 shadow-xl bg-white p-5 sm:p-6">
            <p class="font-mono text-[11px] uppercase tracking-wider text-brand-mid">Connexions des habitants, par jour</p>
            <svg viewBox="0 0 600 250" class="mt-4 w-full" role="img" aria-label="Graphique illustratif : le nombre de connexions d'habitants par jour augmente après l'envoi du courrier d'information puis décroît">
              <!-- axes (sans graduations) -->
              <path d="M40 10 V190 H590" fill="none" stroke="#1B2A3B" stroke-opacity=".35" stroke-width="1.5"/>
              <path d="M40 10 l-4 8 h8 z" fill="#1B2A3B" fill-opacity=".35"/>
              <path d="M590 190 l-8 -4 v8 z" fill="#1B2A3B" fill-opacity=".35"/>
              <!-- barres -->
              <g>
                <rect v-for="(v, i) in connexions" :key="i" :x="48 + i * 17.8" :width="12" :y="190 - v * 1.65" :height="v * 1.65" rx="2"
                  :fill="i === jourSurvol ? '#c44a00' : (i >= 5 ? '#E8651A' : '#1B2A3B')" :fill-opacity="i === jourSurvol ? 1 : (i >= 5 ? .85 : .35)"
                  class="transition-colors" @mouseenter="jourSurvol = i" @mouseleave="jourSurvol = -1" />
              </g>
              <!-- repère : envoi du courrier -->
              <path d="M133 22 V190" stroke="#2E9E3A" stroke-width="1.5" stroke-dasharray="4 4"/>
              <text x="139" y="30" font-family="Lato, sans-serif" font-size="17" font-weight="700" fill="#1F7A2B">Courrier envoyé</text>
              <!-- repère : jour survolé -->
              <text v-if="jourSurvol >= 0" :x="Math.min(48 + jourSurvol * 17.8 + 6, 560)" y="216" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="16" fill="#c44a00">J{{ jourSurvol + 1 }}</text>
              <text x="48" y="216" font-family="IBM Plex Mono, monospace" font-size="16" fill="#6b6b6b" v-if="jourSurvol < 0">J1</text>
              <text x="560" y="216" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="16" fill="#6b6b6b" v-if="jourSurvol < 0">J30</text>
              <text x="315" y="242" text-anchor="middle" font-family="Lato, sans-serif" font-size="16" fill="#6b6b6b">Jours</text>
              <text transform="translate(16 100) rotate(-90)" text-anchor="middle" font-family="Lato, sans-serif" font-size="16" fill="#6b6b6b">Connexions</text>
            </svg>
            <p class="mt-2 font-mono text-[11px] text-brand-mid">Graphique illustratif : les pics suivent les courriers et les relances, vous voyez si les habitants se saisissent de la démarche.</p>
          </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref, reactive, computed, watch, onMounted, onBeforeUnmount } from 'vue'

// Nombre moyen de parcelles par commune (PACA, Occitanie, Nouvelle-Aquitaine), d'après la base cadastrale
const parcellesParCommune = '3 320'

const open = reactive({ carte: false, parcelle: false, dashboard: false, prediagnostic: false, terrain: false, fiches: false, courriers: false, photos: false, citoyen: false })

const nav = [
  { id: 'carte', num: '01', short: 'Carte' },
  { id: 'parcelle', num: '02', short: 'Parcelle' },
  { id: 'dashboard', num: '03', short: 'Dashboard' },
  { id: 'prediagnostic', num: '04', short: 'Pré-diagnostic' },
  { id: 'terrain', num: '05', short: 'Terrain' },
  { id: 'fiches', num: '06', short: 'Fiches PDF' },
  { id: 'courriers', num: '07', short: 'Courriers' },
  { id: 'photos', num: '08', short: 'Photos' },
  { id: 'citoyen', num: '09', short: 'Citoyens' },
]

const carte = {
  points: [
    'Couches métier : zonage OLD, parcelles cadastrales (DGFiP), tronçons de route et voies d\'accès, installations soumises (IGN), PLU (GPU), PPRIF (préfets), zonage informatif du débroussaillement (IGN).',
    'Mesure de distances et de superficies, géo-notes (annotations géolocalisées).',
    'Recherche d\'une parcelle, d\'une adresse ou de coordonnées (compatible Google Maps).',
    'Classement de voirie : identifier les OLD linéaires qui incombent à la commune.',
  ],
  besoin: [
    'Une vue globale et immédiate du territoire et de ses obligations réglementaires.',
    'Afficher uniquement les OLD communales → débroussailler là où c\'est nécessaire, et économiser temps et argent.',
  ],
}
const parcelle = {
  points: [
    'Distinction claire entre la parcelle génératrice et les parcelles tierces impactées.',
    'Superficie, nombre de parcelles traversées, distance réglementaire ; décomposition des surfaces à débroussailler, parcelle par parcelle.',
    'Statut de suivi horodaté (À faire · En cours · Terminé · Non concerné) et commentaires synchronisés.',
    'Export .kml (Google Earth) et fiche .pdf imprimable.',
  ],
  besoin: [
    'Identifier précisément qui doit débroussailler quoi, et sur quelle surface.',
    'Un suivi opérationnel, partagé et traçable — et une preuve des actions réalisées.',
  ],
}
const dashboard = {
  points: [
    'Chiffres clés : parcelles génératrices, parcelles impactées, surfaces OLD.',
    'Distribution des OLD par zone du PLU et par taille.',
    'Suivi global du débroussaillement et consultation des notes.',
    'Téléchargement en lot des fiches .pdf et des .kml.',
  ],
  besoin: ['Un véritable tableau de bord de gestion pour décider, prioriser et rendre compte.'],
}
const terrain = {
  points: [
    'Application pensée pour le mobile et la tablette, avec géolocalisation GPS en temps réel.',
    'Consultation des OLD et saisie directe du statut sur site.',
    'Géo-notes et observations synchronisées dans le cloud en temps réel.',
    'Fonctionne aussi hors réseau : les saisies sont mises en attente puis synchronisées au retour de la couverture.',
  ],
  besoin: ['Faire le lien entre le bureau et le terrain — sans aucune ressaisie.'],
}
const fiches = {
  points: [
    'Identification de la parcelle et synthèse des obligations : surface OLD, parcelles impactées, distance réglementaire, pré-diagnostic, zonage PLU, PPRIF.',
    'Carte des zones OLD, des installations et des lignes électriques concernées, et détail des surfaces à débroussailler, parcelle par parcelle.',
    'Un QR code renvoie vers la parcelle en ligne, sans inscription.',
    'Prête à imprimer et à remettre à l\'administré — export à l\'unité ou en lot pour toute la commune.',
  ],
  besoin: [
    'Donner à chaque propriétaire un document clair et opposable sur ses obligations.',
    'Conserver une preuve documentée, à l\'échelle de la parcelle comme de la commune.',
  ],
}
const courriers = {
  points: [
    'Génère automatiquement les courriers Word à partir des données SIG (parcelle, surface, axe, PR), sur les modèles habillés aux couleurs de la mairie.',
    'La fiche PDF de la parcelle, avec son plan, est jointe automatiquement au courrier.',
    'Courriers aux voisins : le détail est suivi parcelle par parcelle et propriétaire par propriétaire, du courrier d\'information jusqu\'à la mise en demeure.',
    'Suit l\'avancement de chaque dossier via des statuts de procédure horodatés, de l\'information à la saisine du préfet.',
    'Alerte quand un délai est dépassé, et colorise la carte « Suivi des courriers » selon l\'étape atteinte par chaque parcelle génératrice.',
    'Export Excel du suivi complet.',
  ],
  besoin: [
    'Gain de temps : plus aucune saisie manuelle des données parcellaires.',
    'Sécurité juridique : historique horodaté de chaque transition de statut (preuve de procédure).',
  ],
}

const prediag = {
  points: [
    'Pré-diagnostic satellite de la conformité des OLD sur la strate arborée, à partir d\'images SPOT 6/7.',
    'Pour chaque zone OLD et chaque parcelle : un pourcentage d\'écart apparent par rapport à la conformité.',
    'Carte en cinq classes d\'effectifs égaux (du vert au bordeaux) : on voit quelles parcelles sont les plus et les moins éloignées de la conformité, les unes par rapport aux autres.',
    'Liste des contrôles classée par écart apparent décroissant : on commence par les parcelles bâties les plus à risque.',
  ],
  besoin: [
    'Prioriser les contrôles de terrain au lieu de visiter toutes les parcelles.',
    'Gagner du temps et concentrer les moyens de la commune là où l\'enjeu est le plus fort.',
  ],
}
const photos = {
  points: [
    'Photos prises sur le terrain depuis le mobile ou la tablette, avec position GPS, date et heure, et un commentaire.',
    'Jusqu\'à cinq photos par relevé, automatiquement compressées.',
    'Affichées sur la carte, et rattachées à la parcelle ou au tronçon de route concerné : la fiche liste les photos prises à proximité.',
    'Prises hors réseau, elles sont envoyées dès que la couverture revient. Dans l\'espace gestionnaires de pylônes, elles sont classées avant / après travaux par strate.',
  ],
  besoin: [
    'Conserver une preuve datée et localisée de l\'état du terrain avant et après débroussaillement.',
    'Faire remonter les observations des agents sans ressaisie ni photos perdues dans une messagerie.',
  ],
}
const citoyen = {
  points: [
    'Outil de communication pour la commune : vous montrez à vos administrés que la mairie s\'occupe de la protection de ses habitants.',
    'Chaque propriétaire accède aux OLD de sa parcelle sans créer de compte : en scannant le QR code de sa fiche, par un lien direct, ou en cherchant son adresse via le mode citoyen.',
    'Il voit ses obligations, la zone concernée, le zonage et les routes alentour, dans une version claire du mode Parcelle.',
    'Une parcelle sans OLD le dit explicitement, pour éviter les inquiétudes inutiles.',
  ],
  besoin: [
    'Informer sans surcharger les agents : les habitants consultent eux-mêmes leurs obligations.',
    'Mesurer l\'implication des citoyens dans la démarche, grâce au comptage de leurs connexions.',
  ],
}
// Connexions quotidiennes illustratives (30 jours) : pic après le courrier, puis décroissance et petits rebonds
const connexions = [6, 8, 7, 9, 8, 38, 66, 82, 71, 55, 44, 36, 30, 27, 22, 34, 40, 33, 26, 22, 19, 17, 24, 47, 52, 38, 28, 22, 18, 16]
const jourSurvol = ref(-1)
const etapesCitoyen = [
  { n: '1', t: 'Un accès simple', d: 'QR code de la fiche, lien direct dans le courrier, ou recherche par adresse.' },
  { n: '2', t: 'Sa parcelle, sans compte', d: 'Ses obligations, la zone OLD, le zonage et les routes, en mode citoyen.' },
  { n: '3', t: 'Une connexion comptabilisée', d: 'Chaque consultation est mesurée : la commune sait si les citoyens s\'impliquent.' },
]
const classesPrediag = [
  { c: '#1a9850', l: 'Proche de la conformité' },
  { c: '#fee08b', l: '' },
  { c: '#fc8d59', l: '' },
  { c: '#d73027', l: '' },
  { c: '#a50026', l: 'Éloigné de la conformité' },
]

// Carrousel terrain (vues smartphone)
const terrainSlides = [
  { src: '/img/pyrold-showcase-mobile-cadre.webp', label: 'La carte des OLD sur le terrain' },
  { src: '/img/pyrold-terrain-legende.webp', label: 'Légende & couches' },
  { src: '/img/pyrold-terrain-outils.webp', label: 'Outils : mesure de distance, note géolocalisée' },
  { src: '/img/pyrold-terrain-parcelle-carte.webp', label: 'Parcelle : zonage OLD sur la carte' },
  { src: '/img/pyrold-terrain-parcelle-infos.webp', label: 'Parcelle : informations & suivi' },
  { src: '/img/pyrold-terrain-releve.webp', label: 'Nouveau relevé : photo, position, catégorie' },
  { src: '/img/pyrold-terrain-photo.webp', label: 'Photo terrain géolocalisée' },
]

// Carrousel courriers
const courrierSlides = [
  { src: '/img/pyrold-courrier-suivi.webp', label: 'Suivi des courriers — avancement & export' },
  { src: '/img/pyrold-courrier-carte.webp', label: 'La carte se colorise selon l\'avancement de la procédure' },
  { src: '/img/pyrold-courrier-dossier.webp', label: 'Dossier : génération des courriers & historique' },
]

// Frise courriers et contrôles (chaîne de la fiche parcelle)
const chaine = [
  { titre: 'Information du propriétaire (A)', tag: 'courrier', courrier: 'Information (A)' },
  { titre: 'À contrôler', tag: 'à planifier', aide: 'La parcelle entre dans la file de contrôle : on planifie la visite et on prépare la fiche terrain.', champs: [['Date de contrôle prévue', 'à planifier'], ['Agent affecté', 'Police municipale'], ['Fiche parcelle', 'PDF avec carte et zones OLD'], ['Pré-diagnostic', 'estimation par images satellite']] },
  { titre: 'Contrôlé une première fois', tag: 'contrôle', courrier: 'Avis de passage (D)', aide: 'Le propriétaire est prévenu de la visite, puis la parcelle est contrôlée sur le terrain.', champs: [['Date du contrôle', 'à renseigner'], ['Résultat', 'conforme / non conforme'], ['Photos géolocalisées', 'prises depuis le mobile']] },
  { titre: 'Contrôlé une seconde fois', tag: 'contrôle', aide: 'Nouveau passage après le délai laissé au propriétaire : on compare avec le premier contrôle.', champs: [['Date du second contrôle', 'à renseigner'], ['Résultat', 'conforme / non conforme'], ['Comparaison', 'photos avant / après']] },
  { titre: 'Mise en demeure', tag: 'procédure', courrier: 'Mise en demeure (E1)', aide: 'Si la parcelle reste non conforme, le maire met le propriétaire en demeure de réaliser les travaux.', champs: [['Délai accordé', 'à fixer par le maire'], ['Envoi', 'LRAR à chaque propriétaire']] },
  { titre: 'Constat du maire', tag: 'constat', info: 'Obligatoire avant les travaux d\'office : au moins un mois après la mise en demeure (R. 134-5).', champs: [['Date du constat', 'à renseigner (≥ 1 mois après la mise en demeure)'], ['Constat', 'manquement persistant ou régularisé']] },
  { titre: 'Travaux d\'office', tag: 'procédure', courrier: 'Exécution d\'office (G)', aide: 'Si le manquement persiste, la commune fait réaliser les travaux aux frais du propriétaire.', champs: [['Entreprise', 'à désigner'], ['Coût', 'à la charge des propriétaires']] },
]
const tagCls = {
  courrier: 'bg-brand-orange/15 text-brand-orange-deep',
  contrôle: 'bg-brand-dark/[0.07] text-brand-dark/75',
  procédure: 'bg-brand-dark/[0.07] text-brand-dark/75',
  constat: 'bg-brand-dark/[0.07] text-brand-dark/75',
  'à planifier': 'bg-brand-dark/[0.07] text-brand-dark/75',
}
// Couple fictif (démonstration)
const proprietairesExemple = [
  { nom: 'Jean-Marc Lefèvre', role: 'Propriétaire' },
  { nom: 'Sylvie Lefèvre', role: 'Propriétaire' },
]
// État de la frise interactive : envois par étape/propriétaire, validations des étapes sans courrier
const nouvelEtat = () => ({
  envoye: chaine.map(e => e.courrier ? proprietairesExemple.map(() => false) : null),
  valide: chaine.map(() => false),
})
const etat = reactive(nouvelEtat())
const envoye = etat.envoye
const valide = etat.valide
const ouvert = ref(0)
const nbEnvoyes = (i) => envoye[i].filter(Boolean).length
const fait = (i) => chaine[i].courrier ? nbEnvoyes(i) === proprietairesExemple.length : valide[i]
const courante = computed(() => { const i = chaine.findIndex((_, j) => !fait(j)); return i === -1 ? chaine.length : i })
const marquer = (i, val) => { if (chaine[i].courrier) envoye[i].fill(val); else valide[i] = val }
// Cascade : valider l'étape n valide toutes les précédentes ; dévalider l'étape n dévalide toutes les suivantes
const cascade = (i) => {
  if (fait(i)) { for (let j = 0; j < i; j++) marquer(j, true) }
  else { for (let j = i + 1; j < chaine.length; j++) marquer(j, false) }
}
const basculer = (i, k) => {
  envoye[i][k] = !envoye[i][k]
  cascade(i)
  if (fait(i) && i + 1 < chaine.length) ouvert.value = i + 1
}
// Clic sur une étape N : les étapes avant N passent en vert, N devient l'étape en cours ; un second clic la replie
const choisir = (i) => {
  if (ouvert.value === i) { ouvert.value = -1; return }
  for (let j = 0; j < chaine.length; j++) marquer(j, j < i)
  ouvert.value = i
}
const basculerValidation = (i) => { valide[i] = !valide[i]; cascade(i) }
const reinit = () => {
  envoye.forEach((l, i) => l && l.fill(false)); valide.fill(false); ouvert.value = 0
}
const alertes = [
  '60 j sans réponse au courrier 1 → relance en LRAR',
  '30 j sans réponse du propriétaire → refus tacite : transfert de responsabilité',
]

const dashScrolled = ref(false)

// Donut + compteurs Velaux
const circ = 2 * Math.PI * 52
const targets = { gen: 2380, imp: 5670, old: 932, routes: 364, lignes: 16 }
const c = reactive({ gen: 0, imp: 0, old: 0, routes: 0, lignes: 0 })
const nb = (n) => Math.round(n).toLocaleString('fr-FR')
const velauxStats = computed(() => [
  { value: nb(c.gen), label: 'parcelles génératrices' },
  { value: nb(c.imp), label: 'parcelles impactées' },
  { value: nb(c.old) + ' ha', label: 'surface OLD totale' },
  { value: nb(c.routes) + ' ha', label: 'OLD routes' },
  { value: nb(c.lignes) + ' ha', label: 'OLD lignes élec.' },
  { value: '+70 %', label: 'de la commune débroussaillée ·\naugmentation de la « Défendabilité »' },
])

function scrollTo(id) {
  const el = document.getElementById(id)
  if (el) window.scrollTo({ top: el.getBoundingClientRect().top + window.scrollY - (window.innerWidth < 640 ? 118 : 140), behavior: 'smooth' })
}

const active = ref('carte')
const navEl = ref(null)
const canLeft = ref(false)
const canRight = ref(false)
function majBarre() {
  const b = navEl.value
  if (!b) return
  canLeft.value = b.scrollLeft > 8
  canRight.value = b.scrollLeft + b.clientWidth < b.scrollWidth - 8
}
function scrollBar(dir) {
  const b = navEl.value
  if (b) b.scrollBy({ left: dir * b.clientWidth * 0.6, behavior: 'smooth' })
}
// La pastille du module affiché reste visible dans la barre (utile sur petit écran)
watch(active, (id) => {
  const bar = navEl.value, btn = bar && bar.querySelector(`[data-nav="${id}"]`)
  if (!bar || !btn) return
  bar.scrollTo({ left: btn.offsetLeft - (bar.clientWidth - btn.clientWidth) / 2, behavior: 'smooth' })
})
let io = null
function runCounters() {
  const reduce = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches
  if (reduce) { Object.assign(c, targets); return }
  const t0 = performance.now(), dur = 1500
  const step = (t) => {
    const p = Math.min(1, (t - t0) / dur), e = 1 - Math.pow(1 - p, 3)
    c.gen = targets.gen * e; c.imp = targets.imp * e; c.old = targets.old * e; c.routes = targets.routes * e; c.lignes = targets.lignes * e
    if (p < 1) requestAnimationFrame(step); else Object.assign(c, targets)
  }
  requestAnimationFrame(step)
}
onMounted(() => {
  majBarre()
  window.addEventListener('resize', majBarre)
  io = new IntersectionObserver((entries) => {
    entries.forEach((e) => { if (e.isIntersecting && nav.some(n => n.id === e.target.id)) active.value = e.target.id })
  }, { rootMargin: '-45% 0px -50% 0px' })
  nav.forEach((n) => { const el = document.getElementById(n.id); if (el) io.observe(el) })
  const vx = document.getElementById('velaux-band')
  if (vx) {
    const co = new IntersectionObserver((es) => { es.forEach((e) => { if (e.isIntersecting) { runCounters(); co.disconnect() } }) }, { threshold: 0.3 })
    co.observe(vx)
  }
})
onBeforeUnmount(() => { io && io.disconnect(); window.removeEventListener('resize', majBarre) })
</script>

<style scoped>
/* Ascenseur fin mais visible : indique que l'image défile */
.thin-scroll { scrollbar-width: thin; scrollbar-color: rgba(27,42,59,.35) transparent; }
.thin-scroll::-webkit-scrollbar { width: 6px; }
.thin-scroll::-webkit-scrollbar-thumb { background: rgba(27,42,59,.35); border-radius: 9999px; }
.thin-scroll::-webkit-scrollbar-track { background: transparent; }
.scroll-arrow { animation: scroll-nudge 1.6s ease-in-out infinite; }
@keyframes scroll-nudge { 0%, 100% { transform: translateY(-1px); } 50% { transform: translateY(3px); } }
@media (prefers-reduced-motion: reduce) { .scroll-arrow { animation: none; } }
.no-scrollbar { scrollbar-width: none; }
.no-scrollbar::-webkit-scrollbar { display: none; }

/* Encart « Réponse au besoin métier » — vert transparent */
.besoin { margin-top: 2rem; padding: 1rem 0 1rem 1.25rem; border-left: 2px solid #2E9E3A; background: rgba(46, 158, 58, 0.08); }
.besoin-t { font-family: 'IBM Plex Mono', monospace; font-size: 11px; letter-spacing: .08em; text-transform: uppercase; color: #1c5e1e; margin-bottom: .5rem; }

/* Barre navigateur */
.chrome { height: 2.25rem; background: #1B2A3B; display: flex; align-items: center; gap: .375rem; padding: 0 1rem; }
.chrome > span:not(.ml-3) { width: .625rem; height: .625rem; border-radius: 9999px; background: rgba(255,255,255,.25); }
</style>
