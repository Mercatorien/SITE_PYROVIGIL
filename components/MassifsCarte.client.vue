<template>
  <div class="grid lg:grid-cols-12 gap-5">
    <!-- ═════ Carte ═════ -->
    <div class="lg:col-span-8 relative rounded-xl overflow-hidden border border-brand-dark/15 shadow-xl bg-brand-dark h-[480px] sm:h-[620px] lg:h-[680px]">
      <div ref="el" class="!absolute inset-0 massifs-map" aria-label="Carte des niveaux d'accès aux massifs forestiers"></div>

      <!-- Filigrane : aucune carte publiée par les préfectures pour ce jour -->
      <Transition name="fade">
        <div v-if="nonPublie" class="pointer-events-none absolute inset-0 z-[5] flex items-center justify-center overflow-hidden" aria-hidden="true">
          <div class="-rotate-[14deg] text-center px-4 select-none">
            <p class="font-display font-extrabold uppercase tracking-wide text-white/85 text-2xl sm:text-4xl lg:text-5xl leading-tight [text-shadow:0_2px_14px_rgba(0,0,0,.7)]">Données non publiées<br>par les préfectures</p>
            <p class="mt-3 inline-block max-w-[28rem] rounded-xl bg-brand-dark/80 px-3 py-1.5 font-mono text-[11px] sm:text-xs leading-snug text-white">Cartes du {{ jourAffiche }} pas encore diffusées — les massifs s'afficheront en couleur dès leur publication</p>
          </div>
        </div>
      </Transition>

      <!-- Jour : aujourd'hui / demain -->
      <div class="absolute top-3 left-3 z-10 inline-flex rounded-full bg-white/95 backdrop-blur shadow-lg p-1" role="tablist" aria-label="Jour affiché">
        <button v-for="j in jours" :key="j.id" type="button" role="tab" :aria-selected="jour === j.id"
          class="px-3.5 sm:px-4 py-1.5 rounded-full text-left transition" :class="jour === j.id ? 'bg-brand-dark text-white' : 'text-brand-dark hover:bg-brand-cream'"
          @click="basculer(j.id)">
          <span class="block text-xs font-bold leading-tight">{{ j.label }}</span>
          <span class="block font-mono text-[10px] leading-tight opacity-70">{{ j.date }}</span>
        </button>
      </div>

      <!-- Fond de carte -->
      <div class="absolute top-[3.75rem] left-3 sm:top-3 sm:left-auto sm:right-3 z-10 inline-flex rounded-full bg-white/95 backdrop-blur shadow-lg p-1 gap-0.5">
        <button v-for="f in fondsListe" :key="f.id" type="button" class="px-3 py-1.5 rounded-full text-xs font-semibold transition"
          :class="fond === f.id ? 'bg-brand-orange text-white' : 'text-brand-dark hover:bg-brand-cream'" @click="changerFond(f.id)">{{ f.label }}</button>
      </div>

      <!-- Transparence -->
      <label class="hidden sm:block absolute bottom-3 left-3 z-10 rounded-lg bg-white/95 backdrop-blur shadow-lg px-3 py-2 text-[11px] font-mono text-brand-mid">
        Transparence
        <input type="range" min="15" max="90" v-model.number="opacite" class="block w-32 accent-[#E8651A]" @input="appliquerOpacite" />
      </label>

      <!-- Légende de l'échelle du département ouvert -->
      <div v-if="echelleAffichee" class="absolute bottom-3 left-3 right-3 sm:left-auto z-10 sm:max-w-[70%] rounded-lg bg-white/95 backdrop-blur shadow-lg px-3 py-2">
        <p class="text-[11px] font-bold text-brand-dark mb-1.5">Échelle — {{ echelleAffichee.nom }}</p>
        <div class="flex flex-wrap gap-x-3 gap-y-1">
          <span v-for="n in echelleAffichee.niveaux" :key="n.n" class="inline-flex items-center gap-1.5 text-[11px] text-brand-dark">
            <span class="w-3 h-3 rounded-sm border border-black/20" :style="{ background: n.c }"></span>{{ n.n }}
          </span>
          <span v-if="echelleAffichee.ferme" class="inline-flex items-center gap-1.5 text-[11px] text-brand-dark"><span class="w-3 h-3 rounded-sm bg-[#111]"></span>Massif fermé</span>
        </div>
      </div>

      <!-- État du chargement -->
      <Transition name="fade">
        <div v-if="message" class="absolute top-28 sm:top-16 left-1/2 -translate-x-1/2 z-10 max-w-[90%] rounded-lg bg-brand-dark/90 text-white backdrop-blur px-4 py-2.5 text-sm shadow-xl text-center">{{ message }}</div>
      </Transition>
    </div>

    <!-- ═════ Panneau des départements ═════ -->
    <aside class="lg:col-span-4 flex flex-col rounded-xl border border-brand-dark/15 bg-white shadow-xl overflow-hidden h-[380px] sm:h-[460px] lg:h-[680px]">
      <div class="px-5 pt-5 pb-4 border-b border-brand-dark/10">
        <p class="font-mono text-[11px] uppercase tracking-wider text-brand-mid">Carte du {{ jourAffiche }}</p>
        <p class="mt-1 font-display font-bold text-brand-dark text-lg">{{ publies }} / {{ DEPTS.length }} départements publiés</p>
        <div class="mt-3 h-1.5 rounded-full bg-brand-dark/10 overflow-hidden">
          <div class="h-full bg-brand-forest transition-all duration-500" :style="{ width: (publies / DEPTS.length * 100) + '%' }"></div>
        </div>
      </div>

      <div class="flex-1 overflow-y-auto">
        <div v-for="d in blocs" :key="d.code" class="border-b border-brand-dark/10 last:border-0">
          <button type="button" class="w-full flex items-center gap-3 px-5 py-3 text-left hover:bg-brand-cream/70 transition" :aria-expanded="ouvert === d.code" @click="basculerDept(d.code)">
            <span class="font-mono text-xs text-brand-mid w-6">{{ d.code }}</span>
            <span class="flex-1 font-semibold text-sm text-brand-dark">{{ d.nom }}</span>
            <span class="px-2.5 py-1 rounded-full text-[11px] font-bold whitespace-nowrap" :style="{ background: d.chipFond, color: d.chipClair ? '#1B2A3B' : '#fff' }">{{ d.chipTexte }}</span>
            <svg class="w-3.5 h-3.5 text-brand-mid transition-transform" :class="ouvert === d.code ? 'rotate-90' : ''" viewBox="0 0 24 24" fill="currentColor"><path d="M8 5l9 7-9 7z"/></svg>
          </button>
          <div v-if="ouvert === d.code" class="bg-brand-cream/60 px-5 pb-3">
            <div class="flex gap-4 py-2 text-xs">
              <a :href="SITE + '/' + d.code + '/'" target="_blank" rel="noopener" class="font-semibold text-brand-orange-deep hover:underline">Carte officielle ↗</a>
              <a :href="SITE + '/static/' + d.slug + '/import_data/' + fichierJour + '.pdf'" target="_blank" rel="noopener" class="font-semibold text-brand-orange-deep hover:underline">PDF ↗</a>
            </div>
            <button v-for="m in d.lignes" :key="m.id" type="button" class="w-full flex items-center gap-2.5 py-1.5 text-left text-sm text-brand-dark hover:text-brand-orange-deep transition" @click="allerAuMassif(d.code, m.id)">
              <span class="w-3 h-3 rounded-full border border-black/20 flex-none" :style="{ background: m.couleur }"></span>
              <span class="flex-1 truncate">{{ m.nom }}</span>
              <span class="font-mono text-[10px] text-brand-mid whitespace-nowrap">{{ m.texte }}</span>
            </button>
          </div>
        </div>
      </div>
    </aside>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onBeforeUnmount, nextTick } from 'vue'

// ── Configuration ─────────────────────────────────────────────────────────
const SITE = 'https://www.risque-prevention-incendie.fr'
// Les niveaux du jour sont servis par le relais de massifs.pyrovigil.fr (CORS ouvert)
const DONNEES = 'https://massifs.pyrovigil.fr/rpi/'
const NEUTRE = '#e9e5db'
const GEO_MASSIFS = asset('/data/massifs/massifs.geojson')
const GEO_DEPTS = asset('/data/massifs/departements.geojson')

const DEPTS = [
  { code: '04', slug: '4', nom: 'Alpes-de-Haute-Provence' }, { code: '06', slug: '6', nom: 'Alpes-Maritimes' },
  { code: '07', slug: '7', nom: 'Ardèche' }, { code: '11', slug: '11', nom: 'Aude' },
  { code: '13', slug: '13', nom: 'Bouches-du-Rhône' }, { code: '17', slug: '17', nom: 'Charente-Maritime' },
  { code: '20', slug: '20', nom: 'Corse' }, { code: '26', slug: '26', nom: 'Drôme' },
  { code: '30', slug: '30', nom: 'Gard' }, { code: '34', slug: '34', nom: 'Hérault' },
  { code: '42', slug: '42', nom: 'Loire' }, { code: '66', slug: '66', nom: 'Pyrénées-Orientales' },
  { code: '81', slug: '81', nom: 'Tarn' }, { code: '83', slug: '83', nom: 'Var' }, { code: '84', slug: '84', nom: 'Vaucluse' },
]
// Échelles relevées dans les fichiers de style officiels de chaque département (juillet 2026)
const E_STD4 = { 1: '#2e8b3a', 2: '#f2d022', 3: '#ef7d1a', 4: '#d8302f' }
const E_6NIV = { 1: '#00A2E8', 2: '#46B042', 3: '#FFFF04', 4: '#FE860C', 5: '#F80A0A', 6: '#111111' }
const ECH = {
  '04': { c: { 1: '#2e8b3a', 2: '#2e8b3a', 3: '#f2d022', 4: '#ef7d1a', 5: '#d8302f', 6: '#d8302f' }, noir: true },
  '06': { c: E_STD4 }, '07': { c: E_STD4 },
  '11': { c: { 1: '#2e8b3a', 2: '#2e8b3a', 3: '#f2d022', 4: '#ef7d1a', 5: '#d8302f', 6: '#d8302f' }, noir: true },
  '13': { c: { 1: '#2e8b3a', 2: '#2e8b3a', 3: '#d8302f', 4: '#d8302f' } },
  '17': { c: E_6NIV },
  '20': { c: { 1: '#f2d022', 2: '#ef7d1a', 3: '#d8302f', 4: '#d8302f' }, noir: true },
  '26': { c: { 1: '#2e8b3a', 2: '#f2d022', 3: '#d8302f', 4: '#d8302f' } },
  '30': { c: E_STD4 },
  '34': { c: { 1: '#2e8b3a', 2: '#f2d022', 3: '#ef7d1a', 4: '#d8302f', 5: '#111111' } },
  '42': { c: { 1: '#2e8b3a', 2: '#f2d022', 3: '#ef7d1a', 4: '#d8302f', 5: '#111111' } },
  '66': { c: { 1: '#f2d022', 2: '#ef7d1a', 3: '#d8302f' } },
  '81': { c: E_6NIV },
  '83': { c: { 1: '#2e8b3a', 2: '#f2d022', 3: '#ef7d1a', 4: '#d8302f', 5: '#d8302f' } },
  '84': { c: { 1: '#2e8b3a', 2: '#f2d022', 3: '#d8302f', 4: '#d8302f' } },
}
const CLAIRES = ['#f2d022', '#FFFF04', '#46B042', '#00A2E8', NEUTRE]
const nivMax = (code) => Math.max(...Object.keys(ECH[code].c).map(Number))
const couleurNiveau = (code, n) => (!n ? NEUTRE : (ECH[code].c[n] || ECH[code].c[nivMax(code)]))

// ── Jours ────────────────────────────────────────────────────────────────
function dateAMJ(offset) {
  const d = new Date(); d.setDate(d.getDate() + offset)
  const p = n => String(n).padStart(2, '0')
  return { fichier: `${d.getFullYear()}${p(d.getMonth() + 1)}${p(d.getDate())}`,
    affiche: d.toLocaleDateString('fr-FR', { weekday: 'short', day: 'numeric', month: 'short' }) }
}
const jours = [
  { id: 0, label: "Aujourd'hui", date: dateAMJ(0).affiche },
  { id: 1, label: 'Demain', date: dateAMJ(1).affiche },
]
const jour = ref(0)
const jourAffiche = computed(() => dateAMJ(jour.value).affiche)
const fichierJour = computed(() => dateAMJ(jour.value).fichier)

// ── État ─────────────────────────────────────────────────────────────────
const el = ref(null)
const message = ref('')
const opacite = ref(55)
const fond = ref('plan')
const ouvert = ref('')
const echelleAffichee = ref(null)
const donnees = ref({ 0: {}, 1: {} })   // donnees[jour][code] = json | null (non publié) | undefined (réseau)
const chargeFait = { 0: false, 1: false }
const chargeOk = ref({ 0: false, 1: false })      // réactif : jour chargé
const reseauHS = ref({ 0: false, 1: false })      // relais injoignable (≠ « non publié »)
let map = null, popup = null, massifsGeo = null, maplibregl = null, survolId = null

const fondsListe = [{ id: 'plan', label: 'Plan' }, { id: 'ortho', label: 'Photo' }, { id: 'clair', label: 'Clair' }]
const WMTS = 'https://data.geopf.fr/wmts?SERVICE=WMTS&REQUEST=GetTile&VERSION=1.0.0&STYLE=normal&TILEMATRIXSET=PM&TILEMATRIX={z}&TILEROW={y}&TILECOL={x}'

// ── Lecture des niveaux ──────────────────────────────────────────────────
const tab = (code) => { const d = donnees.value[jour.value][code]; return d && d.massifs ? d.massifs : null }
const niveau = (code, id) => { const m = tab(code); if (!m) return 0; const v = m[String(id)]; return v === undefined ? 0 : (Array.isArray(v) ? v[0] : v) }
const procedure = (code, id) => { const m = tab(code); if (!m) return 0; const v = m[String(id)]; return Array.isArray(v) && v.length > 1 ? v[1] : 0 }
const estFerme = (code, id) => !!ECH[code].noir && procedure(code, id) === 1
const couleur = (code, id) => (estFerme(code, id) ? '#111111' : couleurNiveau(code, niveau(code, id)))
const texte = (code, n, ferme) => (ferme ? 'Accès interdit' : (n ? `Niveau ${n} / ${nivMax(code)}` : 'Non publié'))
const niveauMaxDept = (code) => { const m = tab(code); if (!m) return null; let mx = 0; for (const k in m) { const v = Array.isArray(m[k]) ? m[k][0] : m[k]; if (v > mx) mx = v } return mx }

const blocs = computed(() => {
  const feats = massifsGeo ? massifsGeo.features : []
  void donnees.value
  return DEPTS.map(cfg => {
    const src = donnees.value[jour.value][cfg.code]
    const mx = niveauMaxDept(cfg.code)
    const vide = mx === null || mx === 0
    const chipFond = src === undefined ? '#9b9488' : (vide ? NEUTRE : couleurNiveau(cfg.code, mx))
    const lignes = feats.filter(f => f.properties.dept === cfg.code).map(f => {
      const id = f.properties.ID, n = niveau(cfg.code, id), fe = estFerme(cfg.code, id)
      return { id, nom: f.properties.NOM, n, fe, couleur: couleur(cfg.code, id), texte: fe ? 'accès interdit' : (n ? `niv. ${n}/${nivMax(cfg.code)}` : 'non publié') }
    }).sort((a, b) => (b.fe - a.fe) || (b.n - a.n) || a.nom.localeCompare(b.nom))
    return { ...cfg, chipFond, chipClair: CLAIRES.includes(chipFond), lignes,
      chipTexte: src === undefined ? 'indispo.' : (vide ? 'non publié' : `max ${mx}/${nivMax(cfg.code)}`) }
  })
})
const publies = computed(() => { void donnees.value; return DEPTS.filter(c => donnees.value[jour.value][c.code]).length })
// Filigrane : le jour est chargé, le relais répond, mais aucun département n'a publié
const nonPublie = computed(() => chargeOk.value[jour.value] && !reseauHS.value[jour.value] && publies.value === 0)

// ── Chargement des niveaux ───────────────────────────────────────────────
async function fetchJSON(chemin) {
  for (let essai = 0; essai < 2; essai++) {
    const ctl = new AbortController(), t = setTimeout(() => ctl.abort(), 9000)
    try {
      const r = await fetch(`${DONNEES}${chemin}?nocache=${Date.now()}`, { signal: ctl.signal, cache: 'no-store' })
      clearTimeout(t)
      if (r.status === 404) return null
      if (r.ok) return await r.json()
    } catch (e) { clearTimeout(t) }
  }
  return undefined
}
async function chargerJour(j) {
  const d = dateAMJ(j)
  message.value = `Chargement des niveaux du ${d.affiche}…`
  const file = [...DEPTS]
  await Promise.all(Array.from({ length: 4 }, async () => {
    while (file.length) { const cfg = file.shift(); donnees.value[j][cfg.code] = await fetchJSON(`static/${cfg.slug}/import_data/${d.fichier}.json`) }
  }))
  chargeFait[j] = true
  const nb = DEPTS.filter(c => donnees.value[j][c.code]).length
  const hs = DEPTS.every(c => donnees.value[j][c.code] === undefined)
  reseauHS.value[j] = hs
  chargeOk.value[j] = true
  message.value = hs ? 'Niveaux momentanément inaccessibles. Réessayez dans quelques instants.'
    : (nb === 0 ? (j === 1 ? "Cartes du lendemain pas encore publiées — publication en fin d'après-midi (vers 18 h)."
      : "Cartes du jour pas encore publiées par les préfectures.") : '')
  if (message.value) setTimeout(() => { message.value = '' }, 7000)
}
async function basculer(j) {
  jour.value = j
  if (!chargeFait[j]) await chargerJour(j)
  colorier()
}

// ── Carte ────────────────────────────────────────────────────────────────
function colorier() {
  if (!map || !massifsGeo) return
  for (const f of massifsGeo.features) {
    const code = f.properties.dept, id = f.properties.ID
    const n = niveau(code, id), fe = estFerme(code, id)
    f.properties._c = couleur(code, id); f.properties._k = (n === 0 && !fe) ? 0.35 : 1
  }
  map.getSource('massifs')?.setData(massifsGeo)
  appliquerOpacite()
}
function appliquerOpacite() {
  if (!map || !map.getLayer('massifs-fill')) return
  map.setPaintProperty('massifs-fill', 'fill-opacity', ['*', opacite.value / 100, ['get', '_k']])
}
function changerFond(id) {
  fond.value = id
  for (const f of fondsListe) if (map?.getLayer('fond-' + f.id)) map.setLayoutProperty('fond-' + f.id, 'visibility', f.id === id ? 'visible' : 'none')
}
function afficherPopup(code, f, lngLat) {
  const cfg = DEPTS.find(d => d.code === code), id = f.properties.ID
  const n = niveau(code, id), fe = estFerme(code, id), proc = procedure(code, id), fo = couleur(code, id)
  const clair = !fe && CLAIRES.includes(fo)
  popup?.remove()
  popup = new maplibregl.Popup({ closeButton: true, maxWidth: '280px', offset: 6 }).setLngLat(lngLat).setHTML(
    `<div class="mp"><h4>${f.properties.NOM}</h4><p class="mp-s">${cfg.code} — ${cfg.nom} · ${dateAMJ(jour.value).affiche}</p>
     <span class="mp-b" style="background:${fo};color:${clair ? '#1B2A3B' : '#fff'}">${texte(code, n, fe)}</span>
     ${!fe && proc ? '<p class="mp-t">Procédure particulière signalée — voir la carte officielle.</p>' : ''}
     <p class="mp-t">Échelle propre au département (arrêté préfectoral).<br><a href="${SITE}/${cfg.code}/" target="_blank" rel="noopener">Carte officielle ↗</a></p></div>`).addTo(map)
}
function emprise(feats) {
  const b = new maplibregl.LngLatBounds()
  const walk = (c) => { if (typeof c[0] === 'number') b.extend(c); else c.forEach(walk) }
  feats.forEach(f => walk(f.geometry.coordinates))
  return b
}
function basculerDept(code) {
  ouvert.value = ouvert.value === code ? '' : code
  if (ouvert.value) {
    const cfg = ECH[code]
    echelleAffichee.value = { nom: DEPTS.find(d => d.code === code).nom, ferme: !!cfg.noir,
      niveaux: Object.keys(cfg.c).map(Number).sort((a, b) => a - b).map(n => ({ n, c: cfg.c[n] })) }
    map.fitBounds(emprise(massifsGeo.features.filter(f => f.properties.dept === code)), { padding: 40, duration: 900 })
  } else echelleAffichee.value = null
}
function allerAuMassif(code, id) {
  const f = massifsGeo.features.find(x => x.properties.dept === code && x.properties.ID === id)
  if (!f) return
  const b = emprise([f])
  map.fitBounds(b, { padding: 60, duration: 900, maxZoom: 12 })
  afficherPopup(code, f, b.getCenter())
}

onMounted(async () => {
  const mod = await import('maplibre-gl')
  maplibregl = mod.default
  await import('maplibre-gl/dist/maplibre-gl.css')
  if (!el.value) return
  massifsGeo = await (await fetch(GEO_MASSIFS)).json()
  massifsGeo.features.forEach(f => { f.properties.uid = f.properties.dept + '-' + f.properties.ID; f.properties._c = NEUTRE; f.properties._k = 0.35 })
  const deptsGeo = await (await fetch(GEO_DEPTS)).json()

  map = new maplibregl.Map({
    container: el.value, attributionControl: false, minZoom: 4, maxZoom: 16, dragRotate: false,
    center: [3.6, 44.4], zoom: 5.2,
    style: { version: 8, sources: {
      plan:  { type: 'raster', tileSize: 256, tiles: [WMTS + '&LAYER=GEOGRAPHICALGRIDSYSTEMS.PLANIGNV2&FORMAT=image/png'], maxzoom: 18 },
      ortho: { type: 'raster', tileSize: 256, tiles: [WMTS + '&LAYER=ORTHOIMAGERY.ORTHOPHOTOS&FORMAT=image/jpeg'], maxzoom: 19 },
      clair: { type: 'raster', tileSize: 256, tiles: ['https://a.basemaps.cartocdn.com/light_all/{z}/{x}/{y}@2x.png', 'https://b.basemaps.cartocdn.com/light_all/{z}/{x}/{y}@2x.png'], maxzoom: 17 },
    }, layers: [
      { id: 'fond-plan', type: 'raster', source: 'plan' },
      { id: 'fond-ortho', type: 'raster', source: 'ortho', layout: { visibility: 'none' } },
      { id: 'fond-clair', type: 'raster', source: 'clair', layout: { visibility: 'none' } },
    ] },
  })
  map.addControl(new maplibregl.NavigationControl({ showCompass: false }), 'bottom-right')
  map.addControl(new maplibregl.AttributionControl({ compact: true, customAttribution: '© IGN-Géoplateforme · © OpenStreetMap · © CARTO · Données : préfectures / Météo-France / Valabre' }), 'bottom-right')

  let pret = false
  const init = () => {
    if (pret) return
    pret = true
    map.addSource('depts', { type: 'geojson', data: deptsGeo })
    map.addSource('massifs', { type: 'geojson', data: massifsGeo, promoteId: 'uid' })
    map.addLayer({ id: 'massifs-fill', type: 'fill', source: 'massifs', paint: { 'fill-color': ['get', '_c'], 'fill-opacity': ['*', 0.55, ['get', '_k']] } })
    map.addLayer({ id: 'massifs-line', type: 'line', source: 'massifs', paint: {
      'line-color': '#3a352c', 'line-opacity': 0.8,
      'line-width': ['case', ['boolean', ['feature-state', 'hover'], false], 3, 0.8] } })
    map.addLayer({ id: 'depts-line', type: 'line', source: 'depts', paint: { 'line-color': '#1B2A3B', 'line-width': 1.4, 'line-dasharray': [3, 2], 'line-opacity': 0.7 } })
    map.fitBounds(emprise(massifsGeo.features), { padding: 24, duration: 0 })

    map.on('mousemove', 'massifs-fill', (e) => {
      map.getCanvas().style.cursor = 'pointer'
      const id = e.features[0]?.id
      if (survolId !== null && survolId !== id) map.setFeatureState({ source: 'massifs', id: survolId }, { hover: false })
      survolId = id ?? null
      if (survolId !== null) map.setFeatureState({ source: 'massifs', id: survolId }, { hover: true })
    })
    map.on('mouseleave', 'massifs-fill', () => {
      map.getCanvas().style.cursor = ''
      if (survolId !== null) map.setFeatureState({ source: 'massifs', id: survolId }, { hover: false })
      survolId = null
    })
    map.on('click', 'massifs-fill', (e) => {
      const p = e.features[0]?.properties; if (!p) return
      const f = massifsGeo.features.find(x => x.properties.uid === p.uid)
      if (f) afficherPopup(f.properties.dept, f, e.lngLat)
    })
    colorier()
  }
  // Données du jour : chargées sans attendre les tuiles du fond de carte
  chargerJour(0).then(colorier)
  map.on('style.load', init)
  map.on('load', init)
  if (map.isStyleLoaded()) init()
})
onBeforeUnmount(() => { popup?.remove(); map?.remove(); map = null })
</script>

<style scoped>
.fade-enter-active, .fade-leave-active { transition: opacity .4s ease; }
.fade-enter-from, .fade-leave-to { opacity: 0; }
.massifs-map :deep(.maplibregl-ctrl-attrib) { font-size: 10px; }
:global(.mp h4) { font-family: Montserrat, sans-serif; font-weight: 800; font-size: 14px; color: #1B2A3B; margin: 0 18px 2px 0; }
:global(.mp-s) { font-size: 11px; color: #6b6b6b; margin: 0 0 8px; }
:global(.mp-b) { display: inline-block; padding: 3px 10px; border-radius: 999px; font-size: 12px; font-weight: 700; }
:global(.mp-t) { font-size: 11px; color: #6b6b6b; margin: 8px 0 0; line-height: 1.4; }
:global(.mp-t a) { color: #c44a00; font-weight: 700; }
</style>
