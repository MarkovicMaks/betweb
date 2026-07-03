<script setup>
const menu = [
  {
    day: 'Ponedjeljak',
    num: 1,
    dish: 'Bolonjez s Tjesteninom',
    desc: 'Klasični bolonjez, polako kuhan na niskoj vatri.',
    tags: ['Tjestenina', 'Meso']
  },
  {
    day: 'Utorak',
    num: 2,
    dish: 'Istarski Čušpajz',
    desc: 'Gusti varivo od kobasice, bažula i kukuruza.',
    tags: ['Varivo', 'Meso']
  },
  {
    day: 'Srijeda',
    num: 3,
    dish: 'Roštilj Dan',
    desc: 'Ćevapi i pljeskavice od Girnina, uz ajvar i svježi kruh.',
    tags: ['Meso']
  },
  {
    day: 'Četvrtak',
    num: 4,
    dish: 'Sataraš s Tjesteninom',
    desc: 'Umak od paprike, rajčice i luka na maslinovom ulju.',
    tags: ['Tjestenina', 'Povrće']
  },
  {
    day: 'Petak',
    num: 5,
    dish: 'Riba na Gradelama',
    desc: 'Svježa lokalna riba s gradela, ovisi o ulovu tog dana.',
    tags: ['Riba', 'Ovisi o ulovu']
  },
  {
    day: 'Subota',
    num: 6,
    dish: 'Tuna Salata',
    desc: 'Tuna, kukuruz, jaja, kapari — uz svježi kruh.',
    tags: ['Salata', 'Riba']
  },
  {
    day: 'Nedjelja',
    num: 7,
    dish: 'Rižoto',
    desc: 'Kremasti rižoto s povrćem i parmezanom.',
    tags: ['Riža', 'Povrće']
  }
]
</script>

<template>
  <section id="prehrana" class="section section-alt">
    <span class="eyebrow">Ručkovi</span>
    <h2 class="section-title">Prehrana</h2>
    <p class="section-lead">
      Okvirni jelovnik za ručkove — kuhari će se dogovoriti oko točnog rasporeda i
      prilagoditi ga po potrebi (i po tome što je ostalo u frižideru). Za prve dane
      ponesite <strong>20 € u kešu</strong> po osobi za osnovne namirnice, ostalo se
      nadoplaćuje po potrebi.
    </p>

    <div class="menu-grid">
      <div class="card menu-card" v-for="m in menu" :key="m.num">
        <div class="menu-head">
          <span class="menu-day">{{ m.day }}</span>
          <span class="menu-num">{{ m.num }}</span>
        </div>
        <h3>{{ m.dish }}</h3>
        <p>{{ m.desc }}</p>
        <div class="menu-tags">
          <span class="tag" v-for="t in m.tags" :key="t">{{ t }}</span>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.menu-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.5rem;
}

.menu-card {
  display: flex;
  flex-direction: column;
}

.menu-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 0.6rem;
}

.menu-day {
  font-family: var(--font-head);
  font-weight: 600;
  font-size: 0.85rem;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--blue-mid);
}

.menu-num {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 1.8rem;
  height: 1.8rem;
  border-radius: 50%;
  background: var(--sun);
  color: var(--blue-deep);
  font-family: var(--font-head);
  font-weight: 700;
  font-size: 0.9rem;
}

.menu-card h3 {
  margin-bottom: 0.4rem;
}

.menu-card p {
  font-size: 0.92rem;
  margin: 0 0 1rem;
  flex-grow: 1;
}

.menu-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.tag {
  font-size: 0.72rem;
  font-weight: 600;
  color: var(--coral);
  background: rgba(231, 111, 81, 0.12);
  padding: 0.3em 0.75em;
  border-radius: 999px;
}

@media (max-width: 900px) {
  .menu-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 600px) {
  .menu-grid {
    grid-template-columns: 1fr;
  }
}
</style>
