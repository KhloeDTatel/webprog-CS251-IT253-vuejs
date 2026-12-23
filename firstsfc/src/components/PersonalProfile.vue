<script setup>
import { ref, computed, watch } from 'vue'

const hiText = computed(() => {
  const hr = new Date().getHours()
  if (hr < 12) return 'Good morning! (˶ᵔ ᵕ ᵔ˶)'
  if (hr < 18) return 'Good afternoon! (˶ᵔ ᵕ ᵔ˶)'
  return 'Good evening! (˶ᵔ ᵕ ᵔ˶)'
})

const randomFacts = [
  '1. I like swimming though I almost drowned once',
  '2. I have 24 moles',
  '3. I was bitten by a ratsnake',
  '4. I hate bikes so mush',
  '5. The youngest of 3 siblings (all girls!)',
  '6. From my schedule to my to-dos, everything has a neat list~',
  '7. I have two older sisters that I look up to (math wizz and debate pro)'
]

const fIdx = ref(0)
const nextFact = () => {
  fIdx.value = (fIdx.value + 1) % randomFacts.length
}
const prevFact = () => {
  fIdx.value = (fIdx.value - 1 + randomFacts.length) % randomFacts.length
}

const activeFilter = ref('all')
const projects = [
  {
    title: 'Cherry Cipher',
    cat: 'web',
    badge: 'Web + SVG',
    badgeClass: 'tag-pink',
    img: '/images/projects/Cherry_cipher/intro.png',
    desc: 'Interactive cryptography puzzle platform with growing SVG plants & alchemical rarity artifacts.',
    stack: 'HTML5 • CSS3 • JS • Custom SVG'
  },
  {
    title: 'Threadopsy',
    cat: 'mobile',
    badge: 'Android',
    badgeClass: 'tag-purple',
    img: '/images/projects/Threadopsy/fabric report.jpg',
    desc: 'Wardrobe tag scanner app that checks garment fiber ratios, microplastic risk, and fabric care reports.',
    stack: 'Kotlin • Java • Android Studio'
  },
  {
    title: 'Lumé',
    cat: 'web',
    badge: 'Hackathon',
    badgeClass: 'tag-pink',
    img: '/images/projects/LUME/lightmode.png',
    desc: 'AI-powered real-time achievement logger & turnover doc helper built during Build with AI.',
    stack: 'AI Workflow • Web UI • JS'
  },
  {
    title: 'KhloeLore',
    cat: 'mobile',
    badge: 'Mobile',
    badgeClass: 'tag-purple',
    img: '/images/projects/KhloeLore/darkmode.jpg',
    desc: 'My personal memory vault Android app featuring dark mode, splash transitions, and custom entries.',
    stack: 'Java • Android Studio'
  },
  {
    title: 'Unity Multi-Level Game',
    cat: 'game',
    badge: 'Game Dev',
    badgeClass: 'tag-pink',
    img: '/images/projects/GAME_UNITY/home screen.jpeg',
    desc: 'Multi-stage 2D game build scripted in C# with custom level progression and interactive mechanics.',
    stack: 'C# • Unity Engine'
  },
  {
    title: 'Pixel Sprites & 2nd Portfolio',
    cat: 'game',
    badge: 'Pixel + Web',
    badgeClass: 'tag-purple',
    img: '/images/projects/PIXELS/bonsai tree.jpeg',
    desc: 'Custom pixel bonsai/door sprites, storyboards, and my earlier gamified GitHub Pages portfolio.',
    stack: 'Pixel Art • HTML5 • CSS3 • JS'
  }
]

const filteredProjects = computed(() =>
  activeFilter.value === 'all'
    ? projects
    : projects.filter((p) => p.cat === activeFilter.value)
)

const activeAlbum = ref('milestones')
const activeSlide = ref(0)

const picStash = {
  milestones: {
    tab: 'Certs & School',
    label: 'Showing: Certs, Scholarships & Competitions',
    pics: [
      { src: '/images/random pics/LGU_scholarship.jpg', cap: 'LGU scholarship milestone' },
      { src: '/images/random pics/certs.jpg', cap: '1st year grind certificates' },
      { src: '/images/random pics/icsp2.jpg', cap: 'International Computer Science Competition' },
      { src: '/images/CREDLY/Screenshot 2026-11-07 092449.png', cap: 'Credly badges vault' },
      { src: '/images/random pics/quizbee.jpg', cap: 'Quiz bee competition' },
      { src: '/images/random pics/speech grad.jpg', cap: 'Graduation speech @ STI Las Piñas' }
    ]
  },
  friends: {
    tab: 'Oh my life',
    label: 'Showing: Friends & Life',
    pics: [
      { src: '/images/random pics/frens.jpeg', cap: 'My friends since JHS/ELEM' },
      { src: '/images/random pics/w anika.jpeg', cap: 'With Anika!' },
      { src: '/images/random pics/photobooth.jpg', cap: 'Valentines with frens' },
      { src: '/images/random pics/meaftercryingtosql.jpeg', cap: 'Surviving SQL grind lol' },
      { src: '/images/random pics/painting.jpg', cap: 'Find my painting here lmao' },
      { src: '/images/random pics/clarkroadtrip.jpg', cap: 'Roadtrip memories' }
    ]
  },
  pets: {
    tab: 'Petsss',
    label: 'Showing: Betty & Our Pet Birdies',
    pics: [
      { src: '/images/random pics/betty.jpeg', cap: 'Bettyaahh' },
      { src: '/images/random pics/wbetty.jpg', cap: 'Selfie with Betty' },
      { src: '/images/random pics/betty2.jpeg', cap: 'Betty close-up' },
      { src: '/images/random pics/doggo.jpeg', cap: 'Good doggo' },
      { src: '/images/random pics/birdie.jpeg', cap: 'Our pet birdie' },
      { src: '/images/random pics/birdie (2).jpeg', cap: 'Birdie snapshot' }
    ]
  },
  manhwa: {
    tab: 'Top Manhwas',
    label: 'Showing: My Top Manhwa Reads',
    pics: [
      { src: '/images/Manhwa/flower w a sword.png', cap: 'Flower with a Sword' },
      { src: '/images/Manhwa/golden hair elementalist.png', cap: 'The Golden Haired Elementalist' },
      { src: '/images/Manhwa/fortune telling princess.png', cap: 'The Fortune-Telling Princess' },
      { src: '/images/Manhwa/transmigrators piv2.png', cap: 'The Perks of Being an S-Class Heroine' },
      { src: '/images/Manhwa/stepmothersmarchen.png', cap: "A Stepmother's Märchen" }
    ]
  },
  gaming: {
    tab: 'Games',
    label: 'Showing: Games',
    pics: [
      { src: '/images/valorant/my driver aceee.png', cap: 'Valorant ace!' },
      { src: '/images/valorant/my life as pocket sage.png', cap: 'Life as Pocket Sage' },
      { src: '/images/valorant/last player standing lmao.png', cap: 'Last player standing lmao' },
      { src: '/images/genshi/genshin.png', cap: 'Genshin Impact' },
      { src: '/images/genshi/silly mistake roblox.png', cap: 'Silly Roblox moment' }
    ]
  }
}

watch(activeAlbum, () => {
  activeSlide.value = 0
})

const currentAlbum = computed(() => picStash[activeAlbum.value])
const currentPic = computed(() => currentAlbum.value.pics[activeSlide.value])

const nextSlide = () => {
  const total = currentAlbum.value.pics.length
  activeSlide.value = (activeSlide.value + 1) % total
}
const prevSlide = () => {
  const total = currentAlbum.value.pics.length
  activeSlide.value = (activeSlide.value - 1 + total) % total
}
</script>

<template>
  <div class="royal-page">
    <nav class="navbar navbar-expand-md sticky-top top-nav my-3 mx-auto px-4">
      <div class="container-fluid">
        <a class="navbar-brand brand-text d-flex align-items-center gap-2" href="#">
          <span class="brand-dot"></span> KHLOE
        </a>
        <button class="navbar-toggler border-0" type="button" data-bs-toggle="collapse" data-bs-target="#navLinks">
          <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navLinks">
          <ul class="navbar-nav ms-auto align-items-center gap-1">
            <li class="nav-item"><a class="nav-link" href="#" data-bs-toggle="modal" data-bs-target="#aboutModal">Me</a></li>
            <li class="nav-item"><a class="nav-link" href="#" data-bs-toggle="modal" data-bs-target="#projectsModal">Builds</a></li>
            <li class="nav-item"><a class="nav-link" href="#" data-bs-toggle="modal" data-bs-target="#galleryModal">Scrapbook</a></li>
          </ul>
        </div>
      </div>
    </nav>

    <main class="container pb-5">
      <section id="about-sec" class="row g-4 align-items-stretch">
        <div class="col-lg-5">
          <div class="info-box h-100 p-4 text-center d-flex flex-column justify-content-between profile-box">
            <div>
              <div class="d-flex justify-content-between align-items-center mb-3">
                <span class="mini-badge">SEPTEMBER 21, 2007</span>
                <span class="mini-badge">ENTJ 1w2</span>
              </div>

              <div class="pfp-box mx-auto mb-3 shadow-sm">
                <img src="/images/random pics/pic ko.jpg" alt="Me in mink dress" class="w-100 h-100">
              </div>

              <div class="d-flex flex-wrap justify-content-center gap-1 mb-3">
                <span class="tag-pink">BSIT @ APC</span>
                <span class="tag-purple">Las Piñas City</span>
                <span class="tag-pink">MMM Lover</span>
                <span class="tag-purple">Likes Chimken</span>
                <span class="tag-pink">Pet Bunny</span>
                <span class="tag-purple">Likes Violet</span>
                <span class="tag-pink">Hydrangeas Lover</span>
                <span class="tag-purple">Likes Mango Bravo</span>
                <span class="tag-pink">Likes Reading</span>
                <span class="tag-purple">Likes Talking</span>
                <span class="tag-pink">Loves Galaxy</span>
                <span class="tag-purple">Food over things</span>
                <span class="tag-pink">I hate oranges</span>
                <span class="tag-purple">I hate being bored</span>
                <span class="tag-pink">I'm not hardworking, I'm just bored (sometimes)</span>
              </div>
            </div>

            <div class="quote-box p-2 rounded-4">
              "Hardwork wins against unmotivated talent."
            </div>
          </div>
        </div>

        <div class="col-lg-7">
          <div class="row g-3 h-100">
            <div class="col-sm-6">
              <button type="button" class="side-btn box-pink w-100 h-100 p-4 text-start d-flex flex-column justify-content-between" data-bs-toggle="modal" data-bs-target="#aboutModal">
                <span class="sec-label">About me in general</span>
                <div class="mt-3">
                  <h2 class="h4 fw-bold mb-1">Hewoo! (˶ᵔ ᵕ ᵔ˶)</h2>
                  <p class="small mb-0">Intro, scholar lore & my links ↗</p>
                </div>
              </button>
            </div>

            <div class="col-sm-6">
              <button type="button" class="side-btn box-purple w-100 h-100 p-4 text-start d-flex flex-column justify-content-between" data-bs-toggle="modal" data-bs-target="#musicModal">
                <span class="sec-label">Now playing</span>
                <div class="mt-3">
                  <h2 class="h4 fw-bold mb-1">Pufino — Ballad</h2>
                  <p class="small mb-0">Put this on while u scroll~</p>
                </div>
              </button>
            </div>

            <div class="col-sm-6">
              <button type="button" class="side-btn box-purple w-100 h-100 p-4 text-start d-flex flex-column justify-content-between" data-bs-toggle="modal" data-bs-target="#factsModal">
                <span class="sec-label">Facts abt me!</span>
                <div class="mt-3">
                  <h2 class="h4 fw-bold mb-1">Random Facts</h2>
                  <p class="small mb-0">Tap to see all 7 facts abt me</p>
                </div>
              </button>
            </div>

            <div class="col-sm-6">
              <button type="button" class="side-btn box-pink w-100 h-100 p-4 text-start d-flex flex-column justify-content-between" data-bs-toggle="modal" data-bs-target="#academeModal">
                <span class="sec-label">Me in academe</span>
                <div class="mt-3">
                  <h2 class="h4 fw-bold mb-1">School & Badges</h2>
                  <p class="small mb-0">APC, STI, certs & my -10 story</p>
                </div>
              </button>
            </div>

            <div class="col-sm-6">
              <button type="button" class="side-btn box-pink w-100 h-100 p-4 text-start d-flex flex-column justify-content-between" data-bs-toggle="modal" data-bs-target="#projectsModal">
                <span class="sec-label">No bashing pls</span>
                <div class="mt-3">
                  <h2 class="h4 fw-bold mb-1">Things I've Designed & Built</h2>
                  <p class="small mb-0">6 builds • Web, Mobile & Games</p>
                </div>
              </button>
            </div>

            <div class="col-sm-6">
              <button type="button" class="side-btn box-purple w-100 h-100 p-4 text-start d-flex flex-column justify-content-between" data-bs-toggle="modal" data-bs-target="#galleryModal">
                <span class="sec-label">Me touching grass</span>
                <div class="mt-3">
                  <h2 class="h4 fw-bold mb-1">My Random picz</h2>
                  <p class="small mb-0">Scrapbook, petsss, manhwa & games</p>
                </div>
              </button>
            </div>
          </div>
        </div>
      </section>
    </main>

    <div class="modal fade" id="aboutModal" tabindex="-1" aria-hidden="true">
      <div class="modal-dialog modal-lg modal-dialog-centered">
        <div class="modal-content custom-modal p-4">
          <div class="d-flex justify-content-between align-items-center mb-3">
            <span class="sec-label">About me in general</span>
            <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
          </div>
          <h1 class="h3 fw-bold mb-2">{{ hiText }}</h1>
          <p class="mb-3">
            I'm <strong>Kyo</strong>. I enjoy making apps and websites during my free time~ so much that I currently have <strong>4 personal profile websites</strong> (with their own themes) :3, I'm also a <strong>100% SM Foundation College Scholar</strong>. And as you can see, the theme of this (my 5th personal website) is Royal Blue! I like royale colors too~~
          </p>
          <div class="d-flex flex-wrap gap-2">
            <a href="https://github.com/KTatel" target="_blank" rel="noopener" class="btn btn-sm btn-main">Main GitHub (KTatel) ↗</a>
            <a href="https://github.com/KhloeDTatel" target="_blank" rel="noopener" class="btn btn-sm btn-alt">School GitHub (KhloeDTatel) ↗</a>
            <a href="https://www.linkedin.com/in/khloe-tatel/" target="_blank" rel="noopener" class="btn btn-sm btn-main">LinkedIn ↗</a>
            <a href="https://www.credly.com/users/khloe-tatel" target="_blank" rel="noopener" class="btn btn-sm btn-alt">Credly Badges ↗</a>
            <a href="/images/random pics/Tatel_portfolio.html" target="_blank" rel="noopener" class="btn btn-sm btn-main">2nd Portfolio HTML ↗</a>
          </div>
        </div>
      </div>
    </div>

    <div class="modal fade" id="musicModal" tabindex="-1" aria-hidden="true">
      <div class="modal-dialog modal-dialog-centered">
        <div class="modal-content custom-modal box-purple p-4">
          <div class="d-flex justify-content-between align-items-center mb-2">
            <h2 class="h5 fw-bold mb-0">Pufino — Ballad</h2>
            <button type="button" class="btn-close btn-close-white" data-bs-dismiss="modal" aria-label="Close"></button>
          </div>
          <p class="small mb-3">Put this on while u scroll through my builds & random pics~</p>
          <audio controls loop class="w-100 audio-bar">
            <source src="/Pufino - Ballad (freetouse.com).mp3" type="audio/mpeg">
          </audio>
        </div>
      </div>
    </div>

    <div class="modal fade" id="factsModal" tabindex="-1" aria-hidden="true">
      <div class="modal-dialog modal-dialog-centered">
        <div class="modal-content custom-modal box-pink p-4">
          <div class="d-flex justify-content-between align-items-center mb-3">
            <span class="sec-label">Facts abt me!</span>
            <div class="d-flex align-items-center gap-3">
              <span class="small fw-bold">{{ fIdx + 1 }} / {{ randomFacts.length }} facts</span>
              <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
            </div>
          </div>
          <p class="fw-semibold mb-3">{{ randomFacts[fIdx] }}</p>
          <div class="d-flex gap-2">
            <button @click="prevFact" class="btn btn-sm btn-alt w-50" type="button">
              Previous fact
            </button>
            <button @click="nextFact" class="btn btn-sm btn-main w-50" type="button">
              Next fact
            </button>
          </div>
        </div>
      </div>
    </div>

    <div class="modal fade" id="academeModal" tabindex="-1" aria-hidden="true">
      <div class="modal-dialog modal-lg modal-dialog-centered">
        <div class="modal-content custom-modal p-4">
          <div class="d-flex justify-content-between align-items-center mb-3">
            <span class="sec-label">Me in academe</span>
            <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
          </div>
          <div class="row g-3 align-items-center">
            <div class="col-md-7">
              <ul class="list-unstyled mb-0 small">
                <li class="mb-1"><strong>BSIT @ Asia Pacific College</strong> (100% SM Foundation Scholar)</li>
                <li class="mb-1"><strong>SHS @ STI College Las Piñas</strong> — Mobile App & Web Programming (Rank 1 in Class, Rank 2 out of ~150 IT students)</li>
                <li class="mb-1">Linux Foundation badge, IBM SkillsBuild, Media Relations cert, DAC SMAC Start Brand Ambassador, Build with AI & Arduino Day PH 2026</li>
                <li class="mt-2 p-2 rounded-3 note-box">
                  <strong>So that's why</strong> I never became complacent again after getting a <strong>-10</strong> in SHS Mobile Programming because my final app's database broke. Das y I'm kinda bitter at SQL and I prefer Firebase.
                </li>
              </ul>
            </div>
            <div class="col-md-5 text-center">
              <img src="/images/random pics/pababa.jpg" alt="SHS memory" class="img-fluid rounded-4 pic-border shadow-sm shs-pic">
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="modal fade" id="projectsModal" tabindex="-1" aria-hidden="true">
      <div class="modal-dialog modal-xl modal-dialog-centered modal-dialog-scrollable">
        <div class="modal-content custom-modal p-4">
          <div class="d-flex flex-wrap justify-content-between align-items-start gap-2 mb-3">
            <div>
              <span class="sec-label">No bashing pls, It's js my whim to make that</span>
              <h2 class="h4 fw-bold mb-0 mt-1">Things I've Designed & Built</h2>
            </div>
            <div class="d-flex flex-wrap align-items-center gap-2">
              <div class="d-flex flex-wrap gap-1">
                <button class="btn btn-sm cat-btn" :class="{ active: activeFilter === 'all' }" @click="activeFilter = 'all'" type="button">All (6)</button>
                <button class="btn btn-sm cat-btn" :class="{ active: activeFilter === 'web' }" @click="activeFilter = 'web'" type="button">Web & UI</button>
                <button class="btn btn-sm cat-btn" :class="{ active: activeFilter === 'mobile' }" @click="activeFilter = 'mobile'" type="button">Mobile Apps</button>
                <button class="btn btn-sm cat-btn" :class="{ active: activeFilter === 'game' }" @click="activeFilter = 'game'" type="button">Games & Pixel</button>
              </div>
              <button type="button" class="btn-close ms-2" data-bs-dismiss="modal" aria-label="Close"></button>
            </div>
          </div>

          <div class="modal-body p-0">
            <div class="row g-3">
              <div v-for="proj in filteredProjects" :key="proj.title" class="col-md-6 col-lg-4">
                <div class="inner-card h-100 p-3 rounded-4 d-flex flex-column">
                  <img :src="proj.img" :alt="proj.title" class="proj-img rounded-3 mb-2">
                  <div class="d-flex justify-content-between align-items-center mb-1">
                    <h3 class="h6 fw-bold mb-0">{{ proj.title }}</h3>
                    <span :class="proj.badgeClass">{{ proj.badge }}</span>
                  </div>
                  <p class="small mb-2 flex-grow-1">{{ proj.desc }}</p>
                  <span class="stack-text">{{ proj.stack }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="modal fade" id="galleryModal" tabindex="-1" aria-hidden="true">
      <div class="modal-dialog modal-xl modal-dialog-centered modal-dialog-scrollable">
        <div class="modal-content custom-modal p-4">
          <div class="d-flex justify-content-between align-items-center mb-3">
            <span class="sec-label">Me touching grass</span>
            <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
          </div>
          <div class="modal-body p-0">
            <div class="row g-4 align-items-center">
              <div class="col-lg-5">
                <h2 class="h4 fw-bold mb-2">My Random picz</h2>
                <p class="small mb-3">
                  Doing this activity gave me so much nostalgia...it reminds me of making my first HTML/CSS website back in Grade 11 when I was 15 ;-;
                </p>

                <div class="d-flex flex-wrap gap-2 mb-3">
                  <button
                    v-for="(album, key) in picStash"
                    :key="key"
                    class="btn btn-sm album-btn"
                    :class="{ active: activeAlbum === key }"
                    @click="activeAlbum = key"
                    type="button"
                  >
                    {{ album.tab }}
                  </button>
                </div>

                <div class="p-3 rounded-4 box-purple small">
                  <p class="mb-0"><strong>Goal: </strong> Graduate college alongside my friends and live a comfy, happy, successful life.</p>
                </div>
              </div>

              <div class="col-lg-7">
                <div class="position-relative rounded-4 overflow-hidden pic-border shadow-sm ratio ratio-16x9">
                  <img :src="currentPic.src" :alt="currentPic.cap" class="d-block w-100 h-100 object-fit-cover">
                  <div class="carousel-caption d-block bg-dark bg-opacity-50 rounded-3 py-1 px-2">
                    <span class="small fw-semibold">{{ currentPic.cap }}</span>
                  </div>
                  <div class="carousel-controls">
                    <button
                      type="button"
                      @click="prevSlide"
                      class="carousel-nav-btn carousel-nav-prev"
                      aria-label="Previous photo"
                    >
                      ‹
                    </button>
                    <button
                      type="button"
                      @click="nextSlide"
                      class="carousel-nav-btn carousel-nav-next"
                      aria-label="Next photo"
                    >
                      ›
                    </button>
                  </div>
                </div>
                <p class="text-center small fw-semibold mt-2 mb-0">
                  {{ currentAlbum.label }} ({{ activeSlide + 1 }} / {{ currentAlbum.pics.length }})
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Cinzel+Decorative:wght@700;900&family=Cormorant+Garamond:ital,wght@0,600;0,700;1,600&family=Outfit:wght@600;700;800&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap');

:root {
  --page-bg: #0c172a;
  --butter-main: #f4df9e;
  --butter-soft: #fbf2d6;
  --butter-rich: #e5c46b;
  --navy-main: #1b2a4a;
  --navy-deep: #0f1a2e;
  --navy-mid: #283d66;
  --card-bg: rgba(251, 242, 214, 0.94);
  --card-border: rgba(244, 223, 158, 0.34);
  --main-text: #132038;
}

html {
  scroll-behavior: smooth;
}

body {
  background-color: var(--page-bg);
  background-image:
    radial-gradient(at 15% 12%, rgba(56, 97, 168, 0.36) 0px, transparent 52%),
    radial-gradient(at 88% 18%, rgba(27, 42, 74, 0.85) 0px, transparent 55%),
    radial-gradient(at 50% 68%, rgba(229, 196, 107, 0.14) 0px, transparent 56%),
    linear-gradient(180deg, #0b1424 0%, #132340 55%, #0a1220 100%);
  background-attachment: fixed;
  color: var(--butter-soft);
  font-family: 'Plus Jakarta Sans', sans-serif;
  overflow-x: hidden;
  margin: 0;
}

h1, h2, h3 {
  font-family: 'Cormorant Garamond', 'Outfit', serif;
  color: var(--navy-deep);
  letter-spacing: 0.01em;
}

.brand-text {
  font-family: 'Cinzel Decorative', serif;
  font-weight: 700;
  font-size: 1.4rem;
  letter-spacing: 0.16em;
  color: var(--navy-deep);
}

.top-nav {
  max-width: 660px;
  background: rgba(15, 26, 46, 0.92);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(244, 223, 158, 0.45);
  border-radius: 999px;
  box-shadow: 0 12px 28px rgba(5, 10, 20, 0.35);
}

.top-nav .brand-text {
  color: var(--butter-soft);
}

.brand-dot {
  width: 9px;
  height: 9px;
  border-radius: 50%;
  background: var(--butter-main);
  box-shadow: 0 0 0 3px rgba(244, 223, 158, 0.22);
}

.top-nav .nav-link {
  color: var(--butter-soft);
  font-weight: 500;
  font-size: 0.92rem;
  border-radius: 999px;
  padding: 5px 15px;
  transition: background-color 0.2s ease, color 0.2s ease;
}

.top-nav .nav-link:hover {
  background-color: rgba(244, 223, 158, 0.16);
  color: var(--butter-main);
}

.info-box {
  position: relative;
  z-index: 1;
  background: var(--card-bg);
  color: var(--main-text);
  backdrop-filter: blur(12px);
  border: 1px solid var(--card-border);
  border-radius: 24px;
  box-shadow: 0 14px 32px rgba(5, 10, 20, 0.28);
  transition: transform 0.25s ease, border-color 0.25s ease;
}

.info-box:hover {
  border-color: rgba(244, 223, 158, 0.65);
}

.box-purple {
  background: linear-gradient(155deg, #1b2a4a 0%, #0f1a2e 100%);
  color: var(--butter-soft);
  border-color: rgba(244, 223, 158, 0.34);
}

.box-purple h2,
.box-purple h3,
.box-purple p,
.box-purple strong {
  color: var(--butter-soft);
}

.box-pink {
  background: linear-gradient(155deg, #fbf2d6 0%, #f2e1ad 100%);
  color: var(--navy-deep);
}

.mini-badge {
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.05em;
  color: var(--butter-soft);
  background: var(--navy-main);
  padding: 4px 11px;
  border-radius: 999px;
}

.pfp-box {
  width: 300px;
  max-width: 100%;
  height: 500px;
  border-radius: 20px;
  padding: 4px;
  background: linear-gradient(155deg, var(--navy-main), var(--butter-rich), var(--navy-deep));
  overflow: hidden;
}

.pfp-box img {
  border-radius: 16px;
  object-fit: cover;
  object-position: top center;
  display: block;
}

.sec-label {
  display: inline-block;
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--navy-deep);
  background: rgba(255, 255, 255, 0.72);
  border: 1px solid rgba(27, 42, 74, 0.16);
  padding: 4px 12px;
  border-radius: 999px;
}

.box-purple .sec-label {
  color: var(--butter-main);
  background: rgba(244, 223, 158, 0.12);
  border-color: rgba(244, 223, 158, 0.28);
}

.tag-pink {
  font-size: 0.72rem;
  font-weight: 600;
  color: var(--navy-deep);
  background: var(--butter-main);
  border: 1px solid rgba(27, 42, 74, 0.15);
  padding: 3px 10px;
  border-radius: 999px;
}

.tag-purple {
  font-size: 0.72rem;
  font-weight: 600;
  color: var(--butter-soft);
  background: var(--navy-main);
  border: 1px solid rgba(27, 42, 74, 0.3);
  padding: 3px 10px;
  border-radius: 999px;
}

.quote-box {
  background: var(--navy-deep);
  color: var(--butter-soft);
  font-family: 'Cormorant Garamond', serif;
  font-weight: 600;
  font-style: italic;
  font-size: 1.05rem;
  letter-spacing: 0.02em;
  border: 1px solid rgba(244, 223, 158, 0.35);
}

.btn-main {
  background: var(--navy-deep);
  color: var(--butter-soft);
  font-weight: 600;
  border-radius: 999px;
  border: 1px solid var(--navy-deep);
  padding: 0.42rem 0.95rem;
}

.btn-main:hover {
  background: var(--navy-mid);
  color: var(--butter-main);
}

.btn-alt {
  background: var(--butter-soft);
  color: var(--navy-deep);
  font-weight: 600;
  border-radius: 999px;
  border: 1px solid rgba(27, 42, 74, 0.32);
  padding: 0.42rem 0.95rem;
}

.btn-alt:hover {
  background: var(--butter-main);
  color: var(--navy-deep);
}

.side-btn {
  border: 1px solid var(--card-border);
  border-radius: 24px;
  min-height: 185px;
  backdrop-filter: blur(12px);
  box-shadow: 0 12px 28px rgba(5, 10, 20, 0.28);
  transition: transform 0.22s ease, border-color 0.22s ease, box-shadow 0.22s ease;
  cursor: pointer;
}

.side-btn:hover {
  transform: translateY(-4px);
  border-color: var(--butter-main);
  box-shadow: 0 16px 34px rgba(5, 10, 20, 0.38);
}

.side-btn .sec-label {
  align-self: flex-start;
}

.side-btn p {
  opacity: 0.85;
}

.custom-modal {
  background: #fbf2d6;
  color: var(--navy-deep);
  border: 1.5px solid rgba(244, 223, 158, 0.45);
  border-radius: 24px;
  box-shadow: 0 24px 54px rgba(5, 10, 20, 0.45);
}

.custom-modal.box-purple {
  background: linear-gradient(155deg, #1b2a4a 0%, #0f1a2e 100%);
  border-color: rgba(244, 223, 158, 0.35);
}

.audio-bar {
  height: 38px;
  filter: sepia(25%) hue-rotate(175deg) saturate(1.1);
}

.note-box {
  background: rgba(27, 42, 74, 0.07);
  border-left: 3px solid var(--navy-main);
}

.pic-border {
  border: 1.5px solid rgba(27, 42, 74, 0.28);
}

.shs-pic {
  max-height: 155px;
  object-fit: cover;
}

.inner-card {
  background: rgba(255, 252, 241, 0.92);
  border: 1px solid rgba(27, 42, 74, 0.18);
  transition: transform 0.22s ease, border-color 0.22s ease;
}

.inner-card:hover {
  transform: translateY(-3px);
  border-color: var(--navy-main);
}

.proj-img {
  width: 100%;
  height: 145px;
  object-fit: cover;
  border: 1px solid rgba(27, 42, 74, 0.16);
}

.stack-text {
  font-size: 0.74rem;
  font-weight: 700;
  color: var(--navy-mid);
}

.cat-btn,
.album-btn {
  background: rgba(255, 252, 241, 0.85);
  color: var(--navy-deep);
  font-weight: 600;
  border-radius: 999px;
  border: 1px solid rgba(27, 42, 74, 0.26);
}

.cat-btn.active,
.album-btn.active {
  background: var(--navy-deep);
  color: var(--butter-main);
  border-color: var(--navy-deep);
}

.carousel-controls {
  position: static !important;
  width: 0 !important;
  height: 0 !important;
}

.carousel-nav-btn {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  z-index: 3;
  width: 42px;
  height: 42px;
  border-radius: 50%;
  border: 1px solid rgba(244, 223, 158, 0.45);
  background: rgba(15, 26, 46, 0.85);
  color: var(--butter-soft);
  font-size: 1.5rem;
  line-height: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
}

.carousel-nav-btn:hover {
  background: var(--navy-mid);
  color: var(--butter-main);
}

.carousel-nav-prev {
  left: 12px;
}

.carousel-nav-next {
  right: 12px;
}
</style>