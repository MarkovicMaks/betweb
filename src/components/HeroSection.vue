<script setup>
import { onMounted, onUnmounted } from 'vue'
import KUTE from 'kute.js'

const info = {
  year: 2026,
  location: 'Betina, otok Murter, Hrvatska',
  dates: '11. – 17. 7. 2026.',
  people: '~11 prijatelja',
  days: '7 dana'
}

const waveColors = ['#7fc8d9', '#9ed4de', '#bddfe3', '#dbebe7', '#faf6ec']

// Shape A: the original 7-wave divider.
const waveShapesA = [
  'M0 228L21.5 221.5C43 215 86 202 128.8 203C171.7 204 214.3 219 257.2 214C300 209 343 184 385.8 168C428.7 152 471.3 145 514.2 145.7C557 146.3 600 154.7 642.8 166.8C685.7 179 728.3 195 771.2 187.7C814 180.3 857 149.7 878.5 134.3L900 119L900 451L878.5 451C857 451 814 451 771.2 451C728.3 451 685.7 451 642.8 451C600 451 557 451 514.2 451C471.3 451 428.7 451 385.8 451C343 451 300 451 257.2 451C214.3 451 171.7 451 128.8 451C86 451 43 451 21.5 451L0 451Z',
  'M0 232L21.5 231.5C43 231 86 230 128.8 220C171.7 210 214.3 191 257.2 197.7C300 204.3 343 236.7 385.8 244.5C428.7 252.3 471.3 235.7 514.2 226.8C557 218 600 217 642.8 216.7C685.7 216.3 728.3 216.7 771.2 228.7C814 240.7 857 264.3 878.5 276.2L900 288L900 451L878.5 451C857 451 814 451 771.2 451C728.3 451 685.7 451 642.8 451C600 451 557 451 514.2 451C471.3 451 428.7 451 385.8 451C343 451 300 451 257.2 451C214.3 451 171.7 451 128.8 451C86 451 43 451 21.5 451L0 451Z',
  'M0 274L21.5 267.7C43 261.3 86 248.7 128.8 257.2C171.7 265.7 214.3 295.3 257.2 308C300 320.7 343 316.3 385.8 315.7C428.7 315 471.3 318 514.2 313C557 308 600 295 642.8 296.7C685.7 298.3 728.3 314.7 771.2 308.2C814 301.7 857 272.3 878.5 257.7L900 243L900 451L878.5 451C857 451 814 451 771.2 451C728.3 451 685.7 451 642.8 451C600 451 557 451 514.2 451C471.3 451 428.7 451 385.8 451C343 451 300 451 257.2 451C214.3 451 171.7 451 128.8 451C86 451 43 451 21.5 451L0 451Z',
  'M0 351L21.5 353.7C43 356.3 86 361.7 128.8 361C171.7 360.3 214.3 353.7 257.2 345C300 336.3 343 325.7 385.8 330C428.7 334.3 471.3 353.7 514.2 356.2C557 358.7 600 344.3 642.8 343.2C685.7 342 728.3 354 771.2 352.2C814 350.3 857 334.7 878.5 326.8L900 319L900 451L878.5 451C857 451 814 451 771.2 451C728.3 451 685.7 451 642.8 451C600 451 557 451 514.2 451C471.3 451 428.7 451 385.8 451C343 451 300 451 257.2 451C214.3 451 171.7 451 128.8 451C86 451 43 451 21.5 451L0 451Z',
  'M0 414L21.5 412C43 410 86 406 128.8 401.3C171.7 396.7 214.3 391.3 257.2 385.5C300 379.7 343 373.3 385.8 373.7C428.7 374 471.3 381 514.2 387C557 393 600 398 642.8 402.2C685.7 406.3 728.3 409.7 771.2 405.2C814 400.7 857 388.3 878.5 382.2L900 376L900 451L878.5 451C857 451 814 451 771.2 451C728.3 451 685.7 451 642.8 451C600 451 557 451 514.2 451C471.3 451 428.7 451 385.8 451C343 451 300 451 257.2 451C214.3 451 171.7 451 128.8 451C86 451 43 451 21.5 451L0 451Z'
]

// Shape B: the 9-wave variant we morph into and back — same viewBox and
// layer count, just a different silhouette per band, so each path
// tweens straight into its counterpart.
const waveShapesB = [
  'M0 224L16.7 214.8C33.3 205.7 66.7 187.3 100 163.2C133.3 139 166.7 109 200 98.7C233.3 88.3 266.7 97.7 300 116C333.3 134.3 366.7 161.7 400 172.2C433.3 182.7 466.7 176.3 500 151.2C533.3 126 566.7 82 600 83.7C633.3 85.3 666.7 132.7 700 157.3C733.3 182 766.7 184 800 165.8C833.3 147.7 866.7 109.3 883.3 90.2L900 71L900 451L883.3 451C866.7 451 833.3 451 800 451C766.7 451 733.3 451 700 451C666.7 451 633.3 451 600 451C566.7 451 533.3 451 500 451C466.7 451 433.3 451 400 451C366.7 451 333.3 451 300 451C266.7 451 233.3 451 200 451C166.7 451 133.3 451 100 451C66.7 451 33.3 451 16.7 451L0 451Z',
  'M0 127L16.7 124.5C33.3 122 66.7 117 100 136.8C133.3 156.7 166.7 201.3 200 206.8C233.3 212.3 266.7 178.7 300 179.5C333.3 180.3 366.7 215.7 400 214.3C433.3 213 466.7 175 500 154.2C533.3 133.3 566.7 129.7 600 145.7C633.3 161.7 666.7 197.3 700 211.7C733.3 226 766.7 219 800 210.3C833.3 201.7 866.7 191.3 883.3 186.2L900 181L900 451L883.3 451C866.7 451 833.3 451 800 451C766.7 451 733.3 451 700 451C666.7 451 633.3 451 600 451C566.7 451 533.3 451 500 451C466.7 451 433.3 451 400 451C366.7 451 333.3 451 300 451C266.7 451 233.3 451 200 451C166.7 451 133.3 451 100 451C66.7 451 33.3 451 16.7 451L0 451Z',
  'M0 318L16.7 301C33.3 284 66.7 250 100 247.8C133.3 245.7 166.7 275.3 200 273.5C233.3 271.7 266.7 238.3 300 234.8C333.3 231.3 366.7 257.7 400 270.2C433.3 282.7 466.7 281.3 500 276.7C533.3 272 566.7 264 600 250.8C633.3 237.7 666.7 219.3 700 227C733.3 234.7 766.7 268.3 800 271.5C833.3 274.7 866.7 247.3 883.3 233.7L900 220L900 451L883.3 451C866.7 451 833.3 451 800 451C766.7 451 733.3 451 700 451C666.7 451 633.3 451 600 451C566.7 451 533.3 451 500 451C466.7 451 433.3 451 400 451C366.7 451 333.3 451 300 451C266.7 451 233.3 451 200 451C166.7 451 133.3 451 100 451C66.7 451 33.3 451 16.7 451L0 451Z',
  'M0 253L16.7 257C33.3 261 66.7 269 100 277C133.3 285 166.7 293 200 289.8C233.3 286.7 266.7 272.3 300 276.8C333.3 281.3 366.7 304.7 400 323C433.3 341.3 466.7 354.7 500 354.2C533.3 353.7 566.7 339.3 600 327.7C633.3 316 666.7 307 700 316.2C733.3 325.3 766.7 352.7 800 347.5C833.3 342.3 866.7 304.7 883.3 285.8L900 267L900 451L883.3 451C866.7 451 833.3 451 800 451C766.7 451 733.3 451 700 451C666.7 451 633.3 451 600 451C566.7 451 533.3 451 500 451C466.7 451 433.3 451 400 451C366.7 451 333.3 451 300 451C266.7 451 233.3 451 200 451C166.7 451 133.3 451 100 451C66.7 451 33.3 451 16.7 451L0 451Z',
  'M0 375L16.7 365C33.3 355 66.7 335 100 331.3C133.3 327.7 166.7 340.3 200 348.2C233.3 356 266.7 359 300 356.5C333.3 354 366.7 346 400 348.5C433.3 351 466.7 364 500 370.7C533.3 377.3 566.7 377.7 600 367.7C633.3 357.7 666.7 337.3 700 328.7C733.3 320 766.7 323 800 342.2C833.3 361.3 866.7 396.7 883.3 414.3L900 432L900 451L883.3 451C866.7 451 833.3 451 800 451C766.7 451 733.3 451 700 451C666.7 451 633.3 451 600 451C566.7 451 533.3 451 500 451C466.7 451 433.3 451 400 451C366.7 451 333.3 451 300 451C266.7 451 233.3 451 200 451C166.7 451 133.3 451 100 451C66.7 451 33.3 451 16.7 451L0 451Z'
]

let waveTweens = []

onMounted(() => {
  const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  if (reduceMotion) return

  waveTweens = waveShapesA.map((shapeA, i) => {
    const tween = KUTE.fromTo(
      `#hero-wave-${i}`,
      { path: shapeA },
      { path: waveShapesB[i] },
      {
        duration: 8000,
        delay: i * 150,
        repeat: Infinity,
        yoyo: true,
        easing: 'easingSinusoidalInOut'
      }
    )
    tween.start()
    return tween
  })
})

onUnmounted(() => {
  waveTweens.forEach((tween) => tween.stop())
})
</script>

<template>
  <section id="hero" class="hero">
    <div class="hero-inner">
      <h1 class="title">Betina <span class="year">{{ info.year }}</span></h1>
      <p class="subtitle">
        Diplomiranije nego ikad
      </p>

      <div class="facts">
        <div class="fact">
          <span class="fact-num">{{ info.dates }}</span>
          <span class="fact-label">Termin</span>
        </div>
        <div class="fact">
          <span class="fact-num">{{ info.days }}</span>
          <span class="fact-label">Trajanje</span>
        </div>
        <div class="fact">
          <span class="fact-num">{{ info.people }}</span>
          <span class="fact-label">Ekipa</span>
        </div>
      </div>

      <p class="intro">
        Kuća se nalazi u selu Betina, svatko će imati svoje mjesto za spavanje (parovi
        imaju svoje sobe), a točan raspored soba stiže čim se skupe sve informacije.
        Ne morate biti prisutni svih 7 dana — samo javite kada dolazite i kada odlazite.
        Za sva pitanja, samo pitajte — nema glupih pitanja, samo glupi odgovori.
      </p>

    </div>

    <div class="wave-divider">
      <svg class="wave-svg" viewBox="0 0 900 450" preserveAspectRatio="none">
        <path
          v-for="(d, i) in waveShapesA"
          :key="i"
          :id="'hero-wave-' + i"
          :d="d"
          :fill="waveColors[i]"
        />
      </svg>
    </div>
  </section>
</template>

<style scoped>
.hero {
  position: relative;
  padding: 6rem 1.5rem 0;
  background: linear-gradient(160deg, var(--blue-deep) 0%, var(--blue-mid) 55%, var(--blue-light) 100%);
  color: #fff;
  overflow: hidden;
}

.hero::before {
  content: '';
  position: absolute;
  inset: 0;
  background:
    radial-gradient(circle at 85% 20%, rgba(244, 201, 93, 0.35), transparent 40%),
    radial-gradient(circle at 10% 80%, rgba(255, 255, 255, 0.08), transparent 45%);
  pointer-events: none;
}

.hero-inner {
  position: relative;
  max-width: 780px;
  margin: 0 auto;
  padding-bottom: 10rem;
  text-align: center;
}

.title {
  color: #fff;
  font-size: clamp(2.6rem, 8vw, 4.6rem);
  margin-bottom: 0.3em;
}

.year {
  color: var(--sun);
}

.subtitle {
  color: rgba(255, 255, 255, 0.9);
  font-size: 1.15rem;
  max-width: 620px;
  margin: 0 auto 2.2rem;
}

.subtitle strong {
  color: var(--sun);
}

.facts {
  display: flex;
  justify-content: center;
  gap: 1.2rem;
  flex-wrap: wrap;
  margin-bottom: 2.2rem;
}

.fact {
  background: rgba(255, 255, 255, 0.12);
  border: 1px solid rgba(255, 255, 255, 0.25);
  border-radius: var(--radius);
  padding: 0.9rem 1.5rem;
  min-width: 140px;
  backdrop-filter: blur(6px);
}

.fact-num {
  display: block;
  font-family: var(--font-head);
  font-weight: 600;
  font-size: 1.05rem;
  color: var(--sun);
}

.fact-label {
  display: block;
  font-size: 0.8rem;
  color: rgba(255, 255, 255, 0.75);
  margin-top: 0.2em;
}

.intro {
  color: rgba(255, 255, 255, 0.85);
  font-size: 0.98rem;
  max-width: 600px;
  margin: 0 auto 2rem;
}

/* Runs 10% wider than the section on each side so the path's true
   start/end edges (where the morph resampling is least stable) sit
   off-screen — only the calmer middle of the wave is ever visible. */
.wave-divider {
  position: absolute;
  left: -10%;
  bottom: 0;
  width: 120%;
  height: 140px;
}

.wave-svg {
  display: block;
  width: 100%;
  height: 100%;
}

@media (max-width: 640px) {
  .hero {
    padding-top: 4.5rem;
  }
}
</style>
