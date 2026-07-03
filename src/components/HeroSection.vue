<script setup>
const info = {
  year: 2026,
  location: 'Betina, otok Murter, Hrvatska',
  dates: '11. – 17. 7. 2026.',
  people: '~11 prijatelja',
  days: '7 dana'
}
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

      <a href="#stvari" class="btn">Pogledaj što ponijeti ⬇</a>
    </div>

    <svg class="wave-divider" viewBox="0 0 1440 120" preserveAspectRatio="none">
      <path fill="#faf6ec" d="M0,64 C240,120 480,0 720,32 C960,64 1200,120 1440,64 L1440,120 L0,120 Z" />
    </svg>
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
  padding-bottom: 5rem;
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

.wave-divider {
  position: relative;
  width: 100%;
  height: 80px;
}

@media (max-width: 640px) {
  .hero {
    padding-top: 4.5rem;
  }
}
</style>
