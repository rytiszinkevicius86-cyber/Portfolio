<script setup>
import { computed, ref } from 'vue'

const filters = ['Visi darbai', 'Svetainės', 'Produktai', 'Identitetas']
const selectedFilter = ref(filters[0])
const menuOpen = ref(false)

const projects = [
  {
    number: '01',
    title: 'Miesto ritmas',
    type: 'Svetainės',
    description: 'Kultūros renginių platforma, padedanti atrasti, kas vyksta mieste.',
    label: 'KULTŪRA · 2025',
    visual: 'city',
  },
  {
    number: '02',
    title: 'Ramus rytas',
    type: 'Produktai',
    description: 'Kasdienio planavimo programėlės koncepcija geresniems įpročiams kurti.',
    label: 'MOBILIOJI PROGRAMĖLĖ · 2025',
    visual: 'morning',
  },
  {
    number: '03',
    title: 'Forma studio',
    type: 'Identitetas',
    description: 'Šiuolaikiškas vizualinis identitetas nepriklausomai kūrybinei studijai.',
    label: 'PREKĖS ŽENKLAS · 2024',
    visual: 'forma',
  },
]

const visibleProjects = computed(() =>
  selectedFilter.value === filters[0]
    ? projects
    : projects.filter((project) => project.type === selectedFilter.value),
)

function closeMenu() {
  menuOpen.value = false
}

function toggleMenu() {
  menuOpen.value = !menuOpen.value
}
</script>

<template>
  <div class="page-shell">
    <header class="site-header">
      <a class="wordmark" href="#pradzia" aria-label="Vardas Pavardė — pradžia" @click="closeMenu">
        vp<span>.</span>
      </a>
      <button
        class="menu-toggle"
        type="button"
        :aria-expanded="menuOpen"
        aria-controls="primary-navigation"
        :aria-label="menuOpen ? 'Uždaryti meniu' : 'Atidaryti meniu'"
        @click="toggleMenu"
      >
        <span></span><span></span>
      </button>
      <nav id="primary-navigation" class="site-nav" :class="{ 'is-open': menuOpen }" aria-label="Pagrindinė navigacija">
        <a href="#apie" @click="closeMenu">Apie mane</a>
        <a href="#darbai" @click="closeMenu">Darbai</a>
        <a href="#cv" @click="closeMenu">CV</a>
        <a class="nav-contact" href="#kontaktai" @click="closeMenu">Susisiekime <span>↗</span></a>
      </nav>
    </header>

    <main>
      <section id="pradzia" class="hero section-wrap">
        <div class="hero-copy">
          <p class="eyebrow"><span class="status-dot"></span> ATVIRAS NAUJIEMS PROJEKTAMS</p>
          <h1>Sveiki, aš<br /><span>Vardas Pavardė.</span></h1>
          <p class="hero-summary">
            Kuriu prasmingas skaitmenines patirtis — nuo pirmos idėjos iki kruopščiai apgalvoto
            rezultato.
          </p>
          <div class="hero-actions">
            <a class="button button-dark" href="#darbai">Peržiūrėti darbus <span>↘</span></a>
            <a class="text-link" href="#cv">Susipažinti su CV <span>↗</span></a>
          </div>
          <p class="hero-location"><span>⌖</span> Lietuva · dirbu visame pasaulyje</p>
        </div>

        <div class="hero-art" aria-label="Vardas Pavardė portfolio vizualas" role="img">
          <div class="art-topline"><span>ASMENINIS PORTFOLIO</span><span>2025 — 2026</span></div>
          <div class="portrait-mark">vp<span>.</span></div>
          <div class="art-orbit orbit-one"></div>
          <div class="art-orbit orbit-two"></div>
          <div class="art-sticker">KURIU<br />SU TIKSLU <span>✳</span></div>
          <div class="art-caption"><span>01 / 03</span><span>MINIMALUMAS · KŪRYBA · TECHNOLOGIJOS</span></div>
        </div>
      </section>

      <section id="apie" class="about section-wrap section-block">
        <div class="section-heading">
          <p class="eyebrow">01 — APIE MANE</p>
          <h2>Gera idėja verta<br /><span>gero įgyvendinimo.</span></h2>
        </div>
        <div class="about-copy">
          <p>
            Esu kūrybiškas specialistas, kuriam svarbu ne tik tai, kaip produktas atrodo, bet ir
            kokią vertę jis sukuria. Mėgstu aiškiai išgryninti problemas, tyrinėti galimybes ir
            paversti sudėtingus dalykus paprastais.
          </p>
          <div class="skill-list" aria-label="Pagrindinės kompetencijos">
            <span>Skaitmeninė kūryba</span><span>UX / UI</span><span>Strategija</span><span>Vue.js</span>
          </div>
        </div>
      </section>

      <section id="darbai" class="work-section section-block">
        <div class="section-wrap">
          <div class="work-heading">
            <div class="section-heading">
              <p class="eyebrow">02 — ATRINKTI DARBAI</p>
              <h2>Idėjos, virtusios<br /><span>realybe.</span></h2>
            </div>
            <p class="section-note">Keletas projektų, atspindinčių mano požiūrį į kūrybą ir detales.</p>
          </div>
          <div class="filter-row" aria-label="Filtruoti darbus">
            <button
              v-for="filter in filters"
              :key="filter"
              type="button"
              :class="{ 'is-selected': selectedFilter === filter }"
              :aria-pressed="selectedFilter === filter"
              @click="selectedFilter = filter"
            >
              {{ filter }}
            </button>
          </div>
          <div class="project-grid">
            <article v-for="project in visibleProjects" :key="project.number" class="project-card">
              <div class="project-art" :class="`visual-${project.visual}`">
                <span class="project-number">{{ project.number }}</span>
                <template v-if="project.visual === 'city'">
                  <div class="city-window"><span>miesto<br />ritmas<span class="accent-dot">.</span></span><i>ATRASK SAVO MIESTĄ ↗</i></div>
                  <div class="city-sun"></div>
                  <div class="city-block block-one"></div><div class="city-block block-two"></div>
                  <div class="city-block block-three"></div>
                </template>
                <template v-else-if="project.visual === 'morning'">
                  <div class="phone-card"><span class="phone-time">9:41</span><span class="phone-greeting">Labas rytas,<br /><b>Augustė ☀</b></span><span class="phone-task">Šiandienos planas <b>03 / 05</b></span><div class="task-lines"><i></i><i></i><i></i></div></div>
                  <div class="morning-sun"></div>
                </template>
                <template v-else>
                  <div class="forma-shape shape-a">F</div><div class="forma-shape shape-b">f</div>
                  <span class="forma-name">FORMA<br />STUDIO</span>
                  <span class="forma-small">FORM FOLLOWS FEELING</span>
                </template>
              </div>
              <div class="project-info">
                <div><p class="project-label">{{ project.label }}</p><h3>{{ project.title }}</h3></div>
                <span class="project-arrow" aria-hidden="true">↗</span>
              </div>
              <p class="project-description">{{ project.description }}</p>
            </article>
          </div>
        </div>
      </section>

      <section id="cv" class="cv section-wrap section-block">
        <div class="cv-intro">
          <p class="eyebrow">03 — PATIRTIS IR CV</p>
          <h2>Kelias, kuris<br /><span>mane atvedė čia.</span></h2>
          <p>Nuolat mokausi, auginu savo įgūdžius ir kiekviename projekte ieškau naujos perspektyvos.</p>
          <a class="button button-outline" href="#kontaktai">Atsisiųsti CV <span>↓</span></a>
          <span class="cv-download-note">CV PDF failą galėsite pridėti čia</span>
        </div>
        <div class="timeline">
          <article class="timeline-entry">
            <span class="timeline-date">2023 — DABAR</span>
            <div><h3>Skaitmeninių produktų kūrėjas</h3><p>Nepriklausoma veikla · Lietuva</p><p class="timeline-detail">Kuriu skaitmeninius sprendimus ir vizualines patirtis įvairaus dydžio projektams.</p></div>
          </article>
          <article class="timeline-entry">
            <span class="timeline-date">2021 — 2023</span>
            <div><h3>Jaunesnysis dizaineris</h3><p>Kūrybinė studija · Vilnius</p><p class="timeline-detail">Prisidėjau prie prekės ženklų, svetainių ir skaitmeninių kampanijų kūrimo.</p></div>
          </article>
          <article class="timeline-entry">
            <span class="timeline-date">2017 — 2021</span>
            <div><h3>Vizualinės komunikacijos studijos</h3><p>Universitetas · Lietuva</p><p class="timeline-detail">Dizaino bakalauras. Daugiausia dėmesio skyriau vizualinei komunikacijai ir skaitmeninei medijai.</p></div>
          </article>
          <div class="cv-skills">
            <p class="eyebrow">ĮRANKIAI IR ĮGŪDŽIAI</p>
            <div><span>Figma</span><span>Vue.js</span><span>HTML / CSS</span><span>Prototipavimas</span><span>Komandinis darbas</span></div>
          </div>
        </div>
      </section>

      <section id="kontaktai" class="contact-section section-wrap">
        <div>
          <p class="eyebrow">04 — SUSISIEKIME</p>
          <h2>Turite įdomią<br />idėją? <span>Pakalbėkime.</span></h2>
        </div>
        <div class="contact-action">
          <p>Atviras bendradarbiavimui ir naujiems iššūkiams.</p>
          <a href="mailto:labas@vardaspavarde.lt" class="contact-email">labas@vardaspavarde.lt <span>↗</span></a>
        </div>
      </section>
    </main>

    <footer class="site-footer section-wrap">
      <a class="wordmark" href="#pradzia">vp<span>.</span></a>
      <p>© 2025 Vardas Pavardė. Sukurta su mintimi.</p>
      <a href="#pradzia">Į viršų ↑</a>
    </footer>
  </div>
</template>
