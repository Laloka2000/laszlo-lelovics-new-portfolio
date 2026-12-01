<template>
  <div id="top">
    <!-- ══════════ HERO ══════════ -->
    <section class="hero-wrap">
      <div class="float-bg" aria-hidden="true">
        <img v-for="(f, i) in floatIcons" :key="i" :src="f.icon" :alt="''" class="float-icon" :style="{
          top: f.top,
          left: f.left,
          width: f.size,
          height: f.size,
          animationDuration: f.duration,
          animationDelay: f.delay,
        }" />
      </div>
      <div class="glow" aria-hidden="true" />
      <div class="page hero-grid">
        <div class="hero-left">
          <span class="pill" v-motion :initial="{ opacity: 0, y: 20 }"
            :enter="{ opacity: 1, y: 0, transition: { duration: 500 } }">
            <span class="dot" />{{ $t('home.available') }}
          </span>

          <h1 class="name" v-motion :initial="{ opacity: 0, y: 24 }"
            :enter="{ opacity: 1, y: 0, transition: { duration: 600, delay: 80 } }">
            <span class="first">{{ $t('home.firstName') }}</span>
            <span class="last">{{ $t('home.lastName') }}</span>
          </h1>

          <div class="role" v-motion :initial="{ opacity: 0, y: 20 }"
            :enter="{ opacity: 1, y: 0, transition: { duration: 500, delay: 160 } }">
            <span class="sigil">// </span>{{ $t('home.roleLabel') }}: {{ $t('home.role') }}
          </div>

          <div class="bio" v-motion :initial="{ opacity: 0, y: 20 }"
            :enter="{ opacity: 1, y: 0, transition: { duration: 500, delay: 220 } }">
            <p>{{ $t('home.bioLine1') }}</p>
            <p>{{ $t('home.bioLine2') }}</p>
          </div>

          <div class="ctas" v-motion :initial="{ opacity: 0, y: 20 }"
            :enter="{ opacity: 1, y: 0, transition: { duration: 500, delay: 280 } }">
            <a href="#projects" @click="scrollTo($event, 'projects')" class="btn btn-primary">
              <FolderGit2 :size="16" />{{ $t('home.ctaProjects') }}
            </a>
            <a href="#contact" @click="scrollTo($event, 'contact')" class="btn btn-secondary">
              <Mail :size="16" />{{ $t('home.ctaContact') }}
            </a>
          </div>
        </div>

        <div class="hero-photo" v-motion :initial="{ opacity: 0, y: 24 }"
          :enter="{ opacity: 1, y: 0, transition: { duration: 600, delay: 160 } }">
          <img :src="photo" :alt="$t('home.profileAlt')" />
          <div class="scan" aria-hidden="true" />
          <div class="badge">
            <span class="label">{{ $t('home.location') }}</span>
            <span class="mono-accent">EN / HU</span>
          </div>
        </div>
      </div>
    </section>

    <!-- ══════════ WORK / WHAT I DO ══════════ -->
    <section id="services" class="page">
      <div class="shead">
        <div>
          <div class="kicker">01</div>
          <h2>{{ $t('work.title') }}</h2>
        </div>
      </div>

      <div class="bento">
        <div v-for="(item, i) in workItems" :key="item.title[locale]" class="card" :class="item.span" v-motion
          :initial="{ opacity: 0, y: 20 }"
          :visibleOnce="{ opacity: 1, y: 0, transition: { duration: 450, delay: i * 60 } }">
          <div class="ico">
            <component :is="item.icon" :size="18" />
          </div>
          <h3>{{ item.title[locale] }}</h3>
          <p>{{ item.desc[locale] }}</p>
        </div>

        <div class="card c2 stat-card" v-motion :initial="{ opacity: 0, y: 20 }"
          :visibleOnce="{ opacity: 1, y: 0, transition: { duration: 450, delay: workItems.length * 60 } }">
          <div class="big">2<span class="accent">+</span></div>
          <p>{{ $t('work.statYears') }}</p>
        </div>
      </div>
    </section>

    <!-- ══════════ ABOUT ══════════ -->
    <section id="about" class="page">
      <div class="shead">
        <div>
          <div class="kicker">02</div>
          <h2>{{ $t('about.title') }}</h2>
        </div>
      </div>

      <div class="about-grid">
        <div class="abody" v-motion :initial="{ opacity: 0, y: 20 }"
          :visibleOnce="{ opacity: 1, y: 0, transition: { duration: 500 } }">
          <p v-html="$t('about.p1')" />
          <p v-html="$t('about.p2')" />
          <p v-html="$t('about.p3')" />
        </div>

        <div class="facts" v-motion :initial="{ opacity: 0, y: 20 }"
          :visibleOnce="{ opacity: 1, y: 0, transition: { duration: 500, delay: 100 } }">
          <div class="frow">
            <MapPin :size="16" /><span class="v">{{ $t('home.location') }}</span>
            <span class="k">{{ $t('about.factLocation') }}</span>
          </div>
          <div class="frow">
            <Languages :size="16" /><span class="v">{{ $t('about.factLangValue') }}</span>
            <span class="k">{{ $t('about.factLang') }}</span>
          </div>
          <div class="frow">
            <CodeXml :size="16" /><span class="v">{{ $t('about.factFocusValue') }}</span>
            <span class="k">{{ $t('about.factFocus') }}</span>
          </div>
          <div class="frow">
            <CircleCheck :size="16" /><span class="v">{{ $t('about.factStatusValue') }}</span>
            <span class="k">{{ $t('about.factStatus') }}</span>
          </div>
        </div>
      </div>
    </section>

    <!-- ══════════ STACK ══════════ -->
    <section id="stack" class="page">
      <div class="shead">
        <div>
          <div class="kicker">03</div>
          <h2>{{ $t('stack.title') }}</h2>
        </div>
      </div>

      <div class="card c4">
        <div class="label">{{ $t('stack.label') }}</div>
        <div class="stackgrid">
          <div v-for="(t, i) in techStack" :key="t.name" class="chip" v-motion :initial="{ opacity: 0, y: 14 }"
            :visibleOnce="{ opacity: 1, y: 0, transition: { duration: 350, delay: i * 30 } }">
            <img :src="t.icon" :alt="t.name" loading="lazy" />
            <span>{{ t.name }}</span>
          </div>
        </div>
      </div>
    </section>

    <!-- ══════════ PROJECTS ══════════ -->
    <section id="projects" class="page">
      <div class="shead">
        <div>
          <div class="kicker">04</div>
          <h2>{{ $t('projects.title') }}</h2>
        </div>
      </div>

      <div class="proj-grid">
        <article v-for="(p, i) in projects" :key="p.title.en" class="pcard" v-motion :initial="{ opacity: 0, y: 20 }"
          :visibleOnce="{ opacity: 1, y: 0, transition: { duration: 450, delay: i * 70 } }">
          <div class="ptop">
            <span class="pnum">{{ String(i + 1).padStart(2, '0') }}</span>
            <div class="plinks">
              <a v-if="p.demoLink" :href="p.demoLink" target="_blank" rel="noopener noreferrer"
                :aria-label="$t('projects.liveDemo')">
                <ArrowUpRight :size="15" />
              </a>
              <a :href="p.codeLink" target="_blank" rel="noopener noreferrer" aria-label="GitHub">
                <Github :size="15" />
              </a>
            </div>
          </div>
          <h3>{{ p.title[locale] }}</h3>
          <p>{{ p.description[locale] }}</p>
          <div class="tags">
            <span v-for="tag in p.tech" :key="tag" class="tag">{{ tag }}</span>
          </div>
        </article>
      </div>
    </section>

    <!-- ══════════ PATH (EXPERIENCE + EDUCATION) ══════════ -->
    <section id="experience" class="page">
      <div class="shead">
        <div>
          <div class="kicker">05</div>
          <h2>{{ $t('path.title') }}</h2>
        </div>
      </div>

      <div class="tl">
        <div v-for="(job, i) in work" :key="job.company.en" class="trow" v-motion :initial="{ opacity: 0, y: 20 }"
          :visibleOnce="{ opacity: 1, y: 0, transition: { duration: 450, delay: i * 90 } }">
          <div>
            <div class="torg"><span class="ico">
                <Briefcase :size="16" />
              </span>{{ job.company[locale] }}</div>
            <div class="tper">{{ job.period }}</div>
          </div>
          <div>
            <h3>{{ job.title[locale] }}</h3>
            <ul>
              <li v-for="(point, j) in job.points" :key="j">
                <Check :size="15" />{{ point[locale] }}
              </li>
            </ul>
          </div>
        </div>

        <div v-for="(edu, i) in education" :key="edu.institution.en" class="trow" v-motion
          :initial="{ opacity: 0, y: 20 }"
          :visibleOnce="{ opacity: 1, y: 0, transition: { duration: 450, delay: (work.length + i) * 90 } }">
          <div>
            <div class="torg"><span class="ico">
                <GraduationCap :size="16" />
              </span>{{ edu.institution[locale] }}</div>
            <div class="tper">{{ edu.period }}</div>
          </div>
          <div>
            <h3>{{ edu.title[locale] }}</h3>
            <ul>
              <li v-for="(point, j) in edu.points" :key="j">
                <Check :size="15" />{{ point[locale] }}
              </li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <!-- ══════════ CONTACT ══════════ -->
    <section id="contact" class="page">
      <div class="contact-card" v-motion :initial="{ opacity: 0, y: 20 }"
        :visibleOnce="{ opacity: 1, y: 0, transition: { duration: 500 } }">
        <span class="kicker">06</span>
        <h2>{{ $t('contact.title') }}</h2>
        <p>{{ $t('contact.subtitle') }}</p>
        <div class="clist">
          <a v-for="link in contactLinks" :key="link.label" :href="link.href"
            :target="link.external ? '_blank' : undefined" :rel="link.external ? 'noopener noreferrer' : undefined"
            class="clink">
            <component :is="link.icon" :size="16" />{{ link.value }}
          </a>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { useI18n } from 'vue-i18n'
import photo from '../assets/images/photo.png'
import
{
  FolderGit2,
  Mail,
  MapPin,
  Languages,
  CodeXml,
  CircleCheck,
  LayoutDashboard,
  Server,
  ShoppingCart,
  Gauge,
  Github,
  Linkedin,
  ArrowUpRight,
  Briefcase,
  GraduationCap,
  Check,
} from 'lucide-vue-next'

const { locale } = useI18n()

function scrollTo(e, id)
{
  e.preventDefault()
  const el = document.getElementById(id)
  if (el)
  {
    const top = el.getBoundingClientRect().top + window.scrollY - 84
    window.scrollTo({ top, behavior: 'smooth' })
  }
}

/* ── what I do ── */
const workItems = [
  {
    icon: LayoutDashboard,
    span: 'c2',
    title: { en: 'Frontend engineering', hu: 'Frontend' },
    desc: {
      en: 'Component-driven interfaces in Vue 3 and React, styled with Tailwind. Accessible, responsive, and quick on real devices.',
      hu: 'Komponensalapú felületek Vue 3-ban és Reactben, Tailwind CSS-sel. Akadálymentes, reszponzív, és valódi eszközökön is gyors.',
    },
  },
  {
    icon: Server,
    span: 'c2',
    title: { en: 'Backend & APIs', hu: 'Backend és API-k' },
    desc: {
      en: 'PHP and Node services: REST endpoints, MySQL data modelling, auth flows and the glue that keeps a product running.',
      hu: 'PHP- és Node.js-szolgáltatások: REST-végpontok, MySQL-adatmodellezés, hitelesítési folyamatok és minden, ami egyben tartja a terméket.',
    },
  },
  {
    icon: ShoppingCart,
    span: '',
    title: { en: 'WordPress & WooCommerce', hu: 'WordPress és WooCommerce' },
    desc: {
      en: 'Custom themes and webshops built from design files.',
      hu: 'Egyedi témák és webshopok, dizájntervek alapján megvalósítva.',
    },
  },
  {
    icon: Gauge,
    span: '',
    title: { en: 'Performance', hu: 'Teljesítmény' },
    desc: {
      en: 'Bundle trimming, lazy loading, and fewer round trips.',
      hu: 'Kisebb bundle-méret, lazy loading, kevesebb felesleges kérés.',
    },
  },
]

/* ── stack ── */
const D = 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/'
const techStack = [
  { name: 'Vue.js', icon: D + 'vuejs/vuejs-original.svg' },
  { name: 'React', icon: D + 'react/react-original.svg' },
  { name: 'Laravel', icon: D + 'laravel/laravel-original.svg' },
  { name: 'Tailwind', icon: D + 'tailwindcss/tailwindcss-original.svg' },
  { name: 'JavaScript', icon: D + 'javascript/javascript-original.svg' },
  { name: 'Node.js', icon: D + 'nodejs/nodejs-original.svg' },
  { name: 'PHP', icon: D + 'php/php-original.svg' },
  { name: 'MySQL', icon: D + 'mysql/mysql-original.svg' },
  { name: 'WordPress', icon: D + 'wordpress/wordpress-plain.svg' },
  { name: 'Python', icon: D + 'python/python-original.svg' },
  { name: 'Git', icon: D + 'git/git-original.svg' },
]

/* ── hero floating background icons ── */
const floatIcons = [
  { icon: D + 'tailwindcss/tailwindcss-original.svg', top: '2%', left: '26%', size: '38px', duration: '9s', delay: '0s' },
  { icon: D + 'react/react-original.svg', top: '34%', left: '3%', size: '48px', duration: '11s', delay: '.6s' },
  { icon: D + 'wordpress/wordpress-plain.svg', top: '4%', left: '85%', size: '42px', duration: '10s', delay: '1.2s' },
  { icon: D + 'nodejs/nodejs-original.svg', top: '58%', left: '92%', size: '44px', duration: '8.5s', delay: '.3s' },
  { icon: D + 'php/php-original.svg', top: '20%', left: '49%', size: '34px', duration: '10.5s', delay: '1.8s' },
  { icon: D + 'javascript/javascript-original.svg', top: '52%', left: '54%', size: '36px', duration: '9.5s', delay: '.9s' },
  { icon: D + 'laravel/laravel-original.svg', top: '78%', left: '10%', size: '32px', duration: '11.5s', delay: '1.5s' },
  { icon: D + 'git/git-original.svg', top: '82%', left: '62%', size: '30px', duration: '9s', delay: '2.1s' },
  { icon: D + 'vuejs/vuejs-original.svg', top: '10%', left: '68%', size: '30px', duration: '10s', delay: '.4s' },
]

/* ── projects ── */
const projects = [
  {
    title: { en: 'Quillnote', hu: 'Quillnote' },
    description: {
      en: 'Medium-style blogging platform built on Laravel 12. Drafts and scheduled posts return 404 instead of 403 to anyone but the author, so unpublished posts don\'t reveal that they exist, and shared query scopes enforce the "published only" rule everywhere, search included. Lazy loading is blocked outside production to catch N+1 queries early. Ships as a multi-stage Docker build running FrankenPHP on Render.',
      hu: 'Medium-szerű blogplatform Laravel 12-vel. A jogosultságkezelés a piszkozatokra és az időzített bejegyzésekre a szerzőn kívül mindenkinek 403 helyett 404-es választ ad, így a nem publikus posztok létezése sem derül ki, a „csak publikált” szabályt pedig, a keresést is beleértve, közös query scope-ok érvényesítik. Éles környezeten kívül a lazy loading tiltva van, így az N+1 lekérdezési hibák fejlesztés közben azonnal kiderülnek. Többlépcsős Docker-buildből készül, és FrankenPHP-vel fut a Renderen.',
    },
    tech: ['Laravel 12', 'PHP 8.4', 'Alpine.js', 'Docker', 'Render'],
    demoLink: 'https://quillnote-p5u7.onrender.com',
    codeLink: 'https://github.com/Laloka2000/quillnote',
  },
  {
    title: { en: 'Tech Stock Watcher', hu: 'Tech Stock Watcher' },
    description: {
      en: 'Stock watchlist PWA. Next.js route handlers proxy Finnhub and Yahoo Finance through an in-memory TTL cache, so API keys never reach the browser and repeated requests don\'t burn the free-tier rate limit. Watchlists live in Supabase Postgres behind row-level security, a database trigger caps each list at 20 tickers, and a guest\'s local list is imported into their account on first login.',
      hu: 'Részvényfigyelő PWA. A Finnhub- és Yahoo Finance-kérések szerveroldali Next.js route handlereken és egy memóriában tárolt TTL-cache-en keresztül futnak, így az API-kulcsok nem jutnak el a böngészőig, az ismételt kérések pedig nem merítik ki az ingyenes csomag limitjét. A figyelőlisták Supabase Postgresben, sorszintű jogosultságkezelés (RLS) mögött tárolódnak, egy trigger már adatbázisszinten legfeljebb 20 tickerre korlátozza őket, a vendégként összeállított lista pedig az első bejelentkezéskor átkerül a fiókba.',
    },
    tech: ['Next.js', 'TypeScript', 'Supabase', 'PostgreSQL', 'Vercel'],
    demoLink: 'https://tech-stock-watcher.vercel.app/',
    codeLink: 'https://github.com/Laloka2000/tech-stock-watcher',
  },
  {
    title: { en: 'Tech News Telegram Bot', hu: 'Telegram-hírbot' },
    description: {
      en: 'Weekly tech digest delivered to Telegram. A GitHub Actions cron job reads six RSS feeds, skips anything already sent using a SQLite table, and posts the new articles as one formatted message. The runner is stateless, so the workflow commits the updated database back to the repo after each run. No server to keep alive.',
      hu: 'Heti technológiai hírösszefoglaló Telegramon. Egy ütemezett GitHub Actions-workflow hat RSS-feedet olvas be, egy SQLite-tábla alapján kihagyja a már elküldött cikkeket, az újakat pedig egyetlen formázott üzenetben küldi el. A runner állapotmentes, ezért a workflow minden futás után visszacommitolja a frissített adatbázist a repóba, így nincs szükség folyamatosan futó szerverre.',
    },
    tech: ['Node.js', 'SQLite', 'GitHub Actions', 'Telegram Bot API'],
    demoLink: null,
    codeLink: 'https://github.com/Laloka2000/tech-news-bot',
  },
  {
    title: { en: 'Weather App', hu: 'Időjárás-alkalmazás' },
    description: {
      en: 'Weather PWA in Vue 3. City suggestions come from the Open-Meteo geocoding API into an accessible, keyboard-friendly combobox; lookups are debounced and stale requests are cancelled with AbortController. OpenWeather\'s 3-hourly forecast is grouped into five days in the city\'s own timezone. A Workbox service worker caches the app and its weather icons, and when the network drops, the last saved weather is shown with the time it was saved.',
      hu: 'Időjárás-előrejelző PWA Vue 3-mal. A városjavaslatok az Open-Meteo geokódoló API-jából érkeznek egy akadálymentes, billentyűzettel is kezelhető keresőmezőbe; a lekérdezés debounce-olt, az elavult kéréseket pedig AbortController szakítja meg. Az OpenWeather háromórás előrejelzését az alkalmazás a város saját időzónája szerint öt napra bontja. A Workbox service worker gyorsítótárazza az alkalmazás fájljait és az időjárás ikonjait, hálózat nélkül pedig az utoljára mentett adatok jelennek meg, a mentés időpontjával.',
    },
    tech: ['Vue 3', 'JavaScript', 'OpenWeather API', 'Workbox', 'Vercel'],
    demoLink: 'https://weather-app-five-rho-41.vercel.app/',
    codeLink: 'https://github.com/Laloka2000/weather-app',
  },
]

/* ── experience & education ── */
const work = [
  {
    period: '2026',
    company: { en: 'AppSolution LLC', hu: 'AppSolution Kft.' },
    title: { en: 'Backend / Full-stack Developer', hu: 'Backend- és full-stack fejlesztő' },
    points: [
      { en: 'Developing REST APIs for mobile applications in PHP', hu: 'REST API-k fejlesztése PHP-ban mobilalkalmazásokhoz' },
      { en: 'Building admin panels and landing pages', hu: 'Adminfelületek és landing page-ek fejlesztése' },
      { en: 'Creating and managing MySQL databases', hu: 'MySQL-adatbázisok létrehozása és kezelése' },
    ],
  },
  {
    period: '2024 – 2025',
    company: { en: 'ITZen LLC', hu: 'ITZen Kft.' },
    title: { en: 'Software Developer', hu: 'Szoftverfejlesztő' },
    points: [
      { en: 'Built web applications with Laravel and Vue.js', hu: 'Webalkalmazások fejlesztése Laravellel és Vue.js-sel' },
      { en: 'Turned business requirements into features together with the dev team', hu: 'Üzleti követelmények megvalósítása a fejlesztőcsapattal együttműködve' },
      { en: 'Maintained existing applications and added new features', hu: 'Meglévő alkalmazások karbantartása, új funkciók fejlesztése' },
      { en: 'Built WordPress and WooCommerce websites and webshops', hu: 'WordPress- és WooCommerce-alapú weboldalak, webshopok készítése' },
    ],
  },
]

const education = [
  {
    period: '2026 –',
    institution: { en: 'University of Szeged', hu: 'Szegedi Tudományegyetem' },
    title: { en: 'Computer Science BSc', hu: 'Programtervező informatikus BSc' },
    points: [
      { en: 'Bachelor\'s degree, in progress', hu: 'Alapképzés, folyamatban' },
      { en: 'Theoretical foundations: algorithms, data structures, theory of computation', hu: 'Elméleti alapok: algoritmusok, adatszerkezetek, számításelmélet' },
      { en: 'Software engineering methodologies and system design', hu: 'Szoftvertechnológia, fejlesztési módszertanok és rendszertervezés' },
    ],
  },
  {
    period: '2021 – 2024',
    institution: { en: 'John von Neumann University', hu: 'Neumann János Egyetem' },
    title: { en: 'Computer Science, associate degree', hu: 'Programtervező informatikus (FOSZK)' },
    points: [
      { en: 'Higher vocational programme with a practical focus', hu: 'Felsőfokú szakképzés, gyakorlati fókusszal' },
      { en: 'Hands-on web development, relational databases and SQL', hu: 'Webfejlesztés, relációs adatbázisok és SQL a gyakorlatban' },
      { en: 'Team projects and a final project', hu: 'Csapatprojektek és záródolgozat' },
    ],
  },
]

/* ── contact ── */
const contactLinks = [
  { label: 'EMAIL', value: 'lelovicslaszlo10@gmail.com', href: 'mailto:lelovicslaszlo10@gmail.com', external: false, icon: Mail },
  { label: 'GITHUB', value: 'github.com/Laloka2000', href: 'https://github.com/Laloka2000', external: true, icon: Github },
  { label: 'LINKEDIN', value: 'linkedin.com/in/laszlo-lelovics', href: 'https://www.linkedin.com/in/l%C3%A1szl%C3%B3-lelovics-987046274/', external: true, icon: Linkedin },
]
</script>

<style scoped>
.page {
  max-width: 1180px;
  margin: 0 auto;
  padding: 96px 28px;
}

.sigil {
  color: var(--color-terminal-accent);
}

/* ── hero ── */
.hero-wrap {
  position: relative;
  overflow: hidden;
}

.hero-wrap .page {
  padding-top: 72px;
  padding-bottom: 88px;
}

.glow {
  position: absolute;
  top: -22%;
  left: 54%;
  width: 760px;
  height: 760px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(0, 255, 136, 0.045), transparent 62%);
  pointer-events: none;
}

.float-bg {
  position: absolute;
  inset: 0;
  overflow: hidden;
  pointer-events: none;
  z-index: 0;
}

.float-icon {
  position: absolute;
  opacity: 0.1;
  filter: grayscale(1) brightness(1.8);
  animation-name: float-drift;
  animation-timing-function: ease-in-out;
  animation-iteration-count: infinite;
  animation-direction: alternate;
}

@keyframes float-drift {
  0% {
    transform: translate(0, 0) rotate(0deg);
  }

  100% {
    transform: translate(14px, -20px) rotate(10deg);
  }
}

@media (prefers-reduced-motion: reduce) {
  .float-icon {
    animation: none;
  }
}

.hero-grid {
  position: relative;
  z-index: 2;
  display: grid;
  grid-template-columns: 1.15fr 0.85fr;
  gap: 56px;
  align-items: center;
}

.pill {
  display: inline-flex;
  align-items: center;
  gap: 9px;
  border: 1px solid var(--color-terminal-border);
  background: var(--color-terminal-accent-dim);
  padding: 7px 14px;
  border-radius: 100px;
  font-family: var(--font-mono);
  font-size: 12px;
  color: var(--color-terminal-muted);
}

.dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: var(--color-terminal-accent);
  box-shadow: 0 0 10px var(--color-terminal-accent);
  flex-shrink: 0;
}

.name {
  font-size: clamp(48px, 7.4vw, 96px);
  font-weight: 900;
  line-height: 0.95;
  letter-spacing: -0.04em;
  margin: 22px 0 18px;
}

.name .first {
  color: var(--color-terminal-accent);
  display: block;
}

.name .last {
  display: block;
}

.role {
  color: var(--color-terminal-muted);
  font-size: 14px;
  margin-bottom: 14px;
}

.bio {
  color: var(--color-terminal-muted);
  font-size: 16px;
  line-height: 1.65;
  max-width: 44ch;
}

.bio p+p {
  margin-top: 6px;
}

.ctas {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
  margin-top: 30px;
}

.btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 13px 20px;
  border-radius: 12px;
  font-size: 14px;
  font-weight: 700;
  transition: 0.2s;
  border: 1px solid transparent;
  cursor: pointer;
}

.btn-primary {
  background: var(--color-terminal-accent);
  color: #06170e;
}

.btn-primary:hover {
  background: #7dffc0;
}

.btn-secondary {
  background: var(--color-terminal-bg);
  border-color: var(--color-terminal-border);
  color: var(--color-terminal-fg);
}

.btn-secondary:hover {
  border-color: var(--color-terminal-accent);
  color: var(--color-terminal-accent);
}

.hero-photo {
  position: relative;
  border-radius: 22px;
  overflow: hidden;
  border: 1px solid var(--color-terminal-border);
  background: rgba(255, 255, 255, 0.02);
  aspect-ratio: 4 / 5;
}

.hero-photo img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  filter: saturate(0.9) contrast(1.05);
}

.scan {
  position: absolute;
  inset: 0;
  background-image: repeating-linear-gradient(0deg, transparent, transparent 3px, rgba(0, 255, 136, 0.03) 3px, rgba(0, 255, 136, 0.03) 6px);
  pointer-events: none;
  mix-blend-mode: screen;
}

.badge {
  position: absolute;
  bottom: 14px;
  left: 14px;
  right: 14px;
  z-index: 3;
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: rgba(0, 0, 0, 0.72);
  backdrop-filter: blur(10px);
  border: 1px solid var(--color-terminal-border);
  border-radius: 13px;
  padding: 11px 14px;
}

.badge .label {
  font-family: var(--font-mono);
  font-size: 11px;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--color-terminal-muted);
}

.mono-accent {
  font-family: var(--font-mono);
  font-size: 12px;
  color: var(--color-terminal-accent);
}

/* ── section heading ── */
.shead {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 28px;
  margin-bottom: 38px;
  padding-bottom: 20px;
  border-bottom: 1px solid var(--color-terminal-border);
}

.kicker {
  font-family: var(--font-mono);
  font-size: 11px;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: var(--color-terminal-accent);
  margin-bottom: 8px;
}

.shead h2 {
  font-size: clamp(28px, 4vw, 42px);
  font-weight: 900;
  letter-spacing: -0.03em;
  line-height: 1;
}

/* ── bento cards (work) ── */
.bento {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 14px;
}

.card {
  background: rgba(255, 255, 255, 0.015);
  border: 1px solid var(--color-terminal-border);
  border-radius: 18px;
  padding: 24px;
  transition: 0.25s;
}

.card:hover {
  border-color: rgba(0, 255, 136, 0.28);
  background: var(--color-terminal-accent-dim);
}

.card .ico {
  width: 38px;
  height: 38px;
  border-radius: 11px;
  display: grid;
  place-items: center;
  background: var(--color-terminal-accent-dim);
  border: 1px solid rgba(0, 255, 136, 0.2);
  color: var(--color-terminal-accent);
  margin-bottom: 16px;
}

.card h3 {
  font-size: 17px;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin-bottom: 7px;
}

.card p {
  color: var(--color-terminal-muted);
  font-size: 14px;
  line-height: 1.6;
}

.c2 {
  grid-column: span 2;
}

.c4 {
  grid-column: span 4;
}

.stat-card {
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.big {
  font-size: clamp(34px, 5vw, 54px);
  font-weight: 900;
  letter-spacing: -0.04em;
  line-height: 1;
}

.big .accent {
  color: var(--color-terminal-accent);
}

.stat-card p {
  margin-top: 10px;
}

/* ── about ── */
.about-grid {
  display: grid;
  grid-template-columns: 1.25fr 0.75fr;
  gap: 14px;
  align-items: stretch;
}

.abody {
  background: rgba(255, 255, 255, 0.015);
  border: 1px solid var(--color-terminal-border);
  border-radius: 18px;
  padding: 34px;
}

.abody :deep(p) {
  color: var(--color-terminal-muted);
  font-size: 15.5px;
  line-height: 1.75;
}

.abody :deep(p + p) {
  margin-top: 16px;
}

.abody :deep(strong) {
  color: var(--color-terminal-fg);
  font-weight: 700;
}

.facts {
  background: rgba(255, 255, 255, 0.015);
  border: 1px solid var(--color-terminal-border);
  border-radius: 18px;
  padding: 24px;
}

.frow {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 0;
  border-bottom: 1px solid var(--color-terminal-border);
  color: var(--color-terminal-accent);
}

.frow:first-child {
  padding-top: 0;
}

.frow:last-child {
  border-bottom: none;
  padding-bottom: 0;
}

.frow .v {
  font-size: 14px;
  font-weight: 500;
  color: var(--color-terminal-fg);
}

.frow .k {
  font-family: var(--font-mono);
  font-size: 10.5px;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--color-terminal-muted);
  margin-left: auto;
}

/* ── stack ── */
.stackgrid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(96px, 1fr));
  gap: 10px;
  margin-top: 20px;
}

.chip {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 9px;
  padding: 16px 8px;
  border: 1px solid var(--color-terminal-border);
  border-radius: 13px;
  background: var(--color-terminal-bg);
  transition: 0.22s;
}

.chip:hover {
  border-color: rgba(0, 255, 136, 0.3);
}

.chip img {
  width: 29px;
  height: 29px;
  filter: grayscale(1) brightness(1.6);
  transition: 0.22s;
}

.chip:hover img {
  filter: none;
}

.chip span {
  font-family: var(--font-mono);
  font-size: 10.5px;
  color: var(--color-terminal-muted);
  letter-spacing: 0.02em;
}

/* ── projects ── */
.proj-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 14px;
}

.pcard {
  background: rgba(255, 255, 255, 0.015);
  border: 1px solid var(--color-terminal-border);
  border-radius: 18px;
  padding: 26px;
  display: flex;
  flex-direction: column;
  gap: 14px;
  transition: 0.25s;
}

.pcard:hover {
  border-color: rgba(0, 255, 136, 0.28);
  background: var(--color-terminal-accent-dim);
}

.ptop {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
}

.pnum {
  font-family: var(--font-mono);
  font-size: 11px;
  color: var(--color-terminal-accent);
  letter-spacing: 0.14em;
}

.plinks {
  display: flex;
  gap: 8px;
}

.plinks a {
  width: 38px;
  height: 38px;
  border-radius: 9px;
  display: grid;
  place-items: center;
  border: 1px solid var(--color-terminal-border);
  color: var(--color-terminal-muted);
  background: var(--color-terminal-bg);
  transition: 0.2s;
}

.plinks a:hover {
  border-color: var(--color-terminal-accent);
  color: var(--color-terminal-accent);
}

.pcard h3 {
  font-size: 20px;
  font-weight: 700;
  letter-spacing: -0.02em;
}

.pcard p {
  color: var(--color-terminal-muted);
  font-size: 14px;
  line-height: 1.6;
  flex: 1;
}

.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 7px;
}

.tag {
  font-family: var(--font-mono);
  font-size: 11px;
  color: var(--color-terminal-muted);
  border: 1px solid var(--color-terminal-border);
  padding: 4px 10px;
  border-radius: 7px;
}

/* ── path (timeline) ── */
.tl {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.trow {
  display: grid;
  grid-template-columns: 220px 1fr;
  gap: 34px;
  background: rgba(255, 255, 255, 0.015);
  border: 1px solid var(--color-terminal-border);
  border-radius: 18px;
  padding: 28px;
  transition: 0.25s;
}

.trow:hover {
  border-color: rgba(0, 255, 136, 0.24);
  background: var(--color-terminal-accent-dim);
}

.torg {
  display: flex;
  align-items: center;
  gap: 10px;
  font-weight: 700;
  font-size: 15px;
  letter-spacing: -0.01em;
}

.torg .ico {
  display: grid;
  place-items: center;
  width: 32px;
  height: 32px;
  border-radius: 9px;
  background: var(--color-terminal-accent-dim);
  border: 1px solid rgba(0, 255, 136, 0.2);
  color: var(--color-terminal-accent);
  flex-shrink: 0;
}

.tper {
  font-family: var(--font-mono);
  font-size: 11.5px;
  color: var(--color-terminal-accent);
  margin-top: 12px;
  letter-spacing: 0.06em;
}

.trow h3 {
  font-size: 19px;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin-bottom: 14px;
}

.trow ul {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 9px;
}

.trow li {
  display: flex;
  gap: 11px;
  color: var(--color-terminal-muted);
  font-size: 14.5px;
  line-height: 1.6;
}

.trow li svg {
  color: var(--color-terminal-accent);
  flex-shrink: 0;
  margin-top: 3px;
}

/* ── contact ── */
.contact-card {
  background: rgba(255, 255, 255, 0.015);
  border: 1px solid var(--color-terminal-border);
  border-radius: 26px;
  padding: 56px 44px;
  text-align: center;
  position: relative;
  overflow: hidden;
}

.contact-card .kicker {
  display: block;
}

.contact-card h2 {
  font-size: clamp(30px, 5vw, 48px);
  font-weight: 900;
  letter-spacing: -0.04em;
  line-height: 1;
  margin: 14px 0 12px;
}

.contact-card>p {
  color: var(--color-terminal-muted);
  font-size: 16px;
  line-height: 1.65;
  max-width: 46ch;
  margin: 0 auto;
}

.clist {
  display: flex;
  gap: 12px;
  justify-content: center;
  flex-wrap: wrap;
  margin-top: 32px;
}

.clink {
  display: inline-flex;
  align-items: center;
  gap: 9px;
  padding: 13px 20px;
  border: 1px solid var(--color-terminal-border);
  border-radius: 12px;
  background: var(--color-terminal-bg);
  color: var(--color-terminal-fg);
  font-size: 14px;
  font-weight: 500;
  transition: 0.2s;
}

.clink svg {
  color: var(--color-terminal-accent);
}

.clink:hover {
  border-color: var(--color-terminal-accent);
  color: var(--color-terminal-accent);
}

@media (hover: hover) {

  .btn:hover,
  .clink:hover {
    transform: translateY(-2px);
  }

  .card:hover,
  .chip:hover,
  .pcard:hover {
    transform: translateY(-3px);
  }
}

/* ── responsive ── */

/* tablet: keep the hero side-by-side, just tighter */
@media (max-width: 1024px) {
  .hero-grid {
    grid-template-columns: 1fr 0.75fr;
    gap: 36px;
  }

  .trow {
    grid-template-columns: 180px 1fr;
    gap: 24px;
  }
}

@media (max-width: 900px) {
  .page {
    padding: 80px 28px;
  }

  .bento {
    grid-template-columns: repeat(2, 1fr);
  }

  .c4 {
    grid-column: span 2;
  }

  .about-grid {
    grid-template-columns: 1fr;
  }

  .abody {
    padding: 28px;
  }

  .trow {
    grid-template-columns: 1fr;
    gap: 16px;
    padding: 24px;
  }
}

/* small tablet / large phone: hero stacks, photo becomes a compact square */
@media (max-width: 720px) {
  .hero-grid {
    grid-template-columns: 1fr;
    gap: 36px;
  }

  .hero-photo {
    width: 100%;
    max-width: 320px;
    aspect-ratio: 1 / 1;
  }
}

@media (max-width: 640px) {
  .page {
    padding: 64px 20px;
  }

  .hero-wrap .page {
    padding-top: 32px;
    padding-bottom: 64px;
  }

  .hero-photo {
    max-width: 240px;
    border-radius: 18px;
  }

  .badge {
    bottom: 10px;
    left: 10px;
    right: 10px;
    padding: 8px 11px;
    border-radius: 10px;
  }

  .name {
    margin: 18px 0 14px;
  }

  .bio {
    font-size: 15px;
  }

  .ctas {
    margin-top: 26px;
  }

  .ctas .btn {
    flex: 1 1 auto;
    justify-content: center;
  }

  .shead {
    margin-bottom: 26px;
    padding-bottom: 16px;
  }

  .bento,
  .proj-grid {
    grid-template-columns: 1fr;
  }

  .c2,
  .c4 {
    grid-column: span 1;
  }

  .card,
  .pcard,
  .facts {
    padding: 20px;
  }

  .abody {
    padding: 22px;
  }

  .abody :deep(p) {
    font-size: 15px;
    line-height: 1.7;
  }

  .stackgrid {
    grid-template-columns: repeat(auto-fill, minmax(84px, 1fr));
    gap: 8px;
  }

  .trow {
    padding: 20px;
  }

  .trow h3 {
    font-size: 17px;
  }

  .trow li {
    font-size: 14px;
  }

  .contact-card {
    padding: 40px 20px;
    border-radius: 20px;
  }

  .clist {
    flex-direction: column;
    align-items: stretch;
  }

  .clink {
    justify-content: center;
    font-size: 13px;
    overflow-wrap: anywhere;
  }
}

/* fewer floating icons on narrow screens so they don't crowd the text */
@media (max-width: 640px) {
  .float-icon:nth-child(odd) {
    display: none;
  }
}
</style>
