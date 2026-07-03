<script setup>
const activities = [
  {
    icon: '🌊',
    title: 'Kupanje',
    text: 'More je tu, pa ga iskoristimo — ujutro za razbuditi se, popodne za rashladiti se, a poneku večer i za noćno kupanje kad netko predloži.'
  },
  {
    icon: '🎲',
    title: 'Društvene igre',
    text: 'Nosite svoje omiljene! Pošto nas je puno više nego što je maksimum za pojedine igre, ne ljutite se ako ne stignete igrati baš tu večer — na redu ste sutra.'
  },
  {
    icon: '🍹',
    title: 'Alkohol',
    text: 'Već je na popisu za pakiranje, ali zaslužuje i vlastitu stavku u rasporedu — degustacije, igre uz piće ili samo pivo na terasi uz zalazak sunca.'
  },
  {
    icon: '🍺',
    title: 'Beer Pong turnir',
    text: 'Godišnji Beer Pong Turnir Betina! Čaše, loptice, uzbuđenje. Bili vi veteran ili novak — donesite svoju igru i borite se za titulu.'
  },
  {
    icon: '🌴',
    title: 'Chilanje',
    text: 'Ponekad je najbolja aktivnost — ne raditi ništa. Ležaljka, hlad i nitko vas nigdje ne treba. Toplo preporučujemo barem jedan dan.'
  },
  {
    icon: '🗺️',
    title: 'Istraživanje otoka',
    text: 'Murter nudi više od plaže ispred kuće — skoknite autom ili biciklom i otkrijte skrivene uvale, konobe i okolna sela.'
  },
  {
    icon: '🧠',
    title: 'PUB quiz',
    text: 'Timski izazov s pitanjima iz svih kategorija — igra se u parovima ili manjim ekipama, uz simboličnu nagradu za pobjednike.'
  },
  {
    icon: '🎳',
    title: 'Boćanje',
    text: 'Set za boćanje je tu, teren je spreman. Savjet: ponesite obranu za gležnjeve, ozljede se ipak događaju svake godine.'
  }
]
</script>

<template>
  <section id="aktivnosti" class="section section-alt">
    <span class="eyebrow">Što nas čeka</span>
    <h2 class="section-title">Aktivnosti</h2>
    <p class="section-lead">
      Pripremljeno je puno stvari, vjerojatno nećemo stići sve — ali ako želite nešto
      specifično, samo recite pa ćemo ubaciti u raspored.
    </p>

    <div class="activities-grid">
      <div class="card activity" v-for="a in activities" :key="a.title">
        <span class="icon">{{ a.icon }}</span>
        <h3>{{ a.title }}</h3>
        <p>{{ a.text }}</p>
      </div>
    </div>
  </section>
</template>

<style scoped>
.activities-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.5rem;
}

.activity .icon {
  font-size: 2rem;
  display: block;
  margin-bottom: 0.6rem;
}

.activity h3 {
  margin-bottom: 0.5rem;
}

.activity p {
  margin: 0;
  font-size: 0.92rem;
}

@media (max-width: 900px) {
  .activities-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 600px) {
  .activities-grid {
    grid-template-columns: 1fr;
  }
}
</style>
