<script setup>
const activities = [
  {
    icon: '🕯️',
    title: '10 Candles',
    text: 'Horor TTRPG (Table Top Role Playing Game) koji traje maksimalno 4h. Vodit ćemo ga za više manjih grupa od 3-4 igrača — priča izgori zajedno sa svijećama.'
  },
  {
    icon: '🎲',
    title: 'Društvene igre',
    text: 'Nosite svoje omiljene! Pošto nas je puno više nego što je maksimum za pojedine igre, ne ljutite se ako ne stignete igrati baš tu večer — na redu ste sutra.'
  },
  {
    icon: '🏖️',
    title: 'Izlet na Slanicu',
    text: 'Treća najljepša plaža u Hrvatskoj, uz nju i napuštena vojna baza za istražiti. Plaža je pješčana i plitka — savršena za picigin. Šetnja traje tek 30-ak minuta.'
  },
  {
    icon: '🍺',
    title: 'Beer Pong turnir',
    text: 'Godišnji Beer Pong Turnir Betina! Čaše, loptice, uzbuđenje. Bili vi veteran ili novak — donesite svoju igru i borite se za titulu.'
  },
  {
    icon: '🎳',
    title: 'Boćanje',
    text: 'Set za boćanje je tu, teren je spreman. Savjet: ponesite obranu za gležnjeve, ozljede se ipak događaju svake godine.'
  },
  {
    icon: '🌙',
    title: 'Ljuljačka & noćno kupanje',
    text: 'Renovirana ljuljačka čeka u dvorištu, a pokojih večeri idemo i na noćno kupanje na plažu dalje od naselja — da ne mučimo previše susjede.'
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
