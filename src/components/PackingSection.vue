<script setup>
const essentials = [
  'Stvari za plažu (ručnik, kupaći, naočale)',
  'Dobre tenisice — nećete svugdje moći u japankama',
  'Barem jedan komad tople odjeće (zna postati hladno za vrijeme oluje)',
  'Ručnik za tuširanje',
  'Krema za sunčanje (ozbiljno, ne zaboravite)',
  'Osobni lijekovi, ako nešto redovito pijete'
]

const funExtras = [
  'Alkohol (da, opet je na popisu — uvijek nedostaje)',
  'Sexy kupaće (samo za muške, ostali nose normalne badiće)',
  'Lufti za plažu',
  'Društvene igre — donesite svoje omiljene',
  'Kockice za D&D / 10 Candles',
  'Vodene pištolje — rat će se dogoditi, pripremite se',
  'Travu, ako ste griješnici',
  'Obranu za gležnjeve (boćanje je opasniji sport nego što izgleda)'
]
</script>

<template>
  <section id="stvari" class="section">
    <span class="eyebrow">Popis za pakiranje</span>
    <h2 class="section-title">Stvari za ponijeti</h2>
    <p class="section-lead">
      Posteljine ima dovoljno za sve, tako da ovdje samo popis stvari koje vrijedi
      strpati u torbu. Nisu sve stavke obavezne (osim jedne — vidi dolje).
    </p>

    <div class="packing-grid">
      <div class="card">
        <h3>Osnovno</h3>
        <ul>
          <li v-for="item in essentials" :key="item">{{ item }}</li>
        </ul>
      </div>

      <div class="card">
        <h3>Za pravu atmosferu 🎉</h3>
        <ul>
          <li v-for="item in funExtras" :key="item">{{ item }}</li>
        </ul>
      </div>
    </div>

    <div class="mandatory">
      <h3>Stvari za NE ponijeti <span>(obavezno)</span></h3>
      <p>Razlog za život — može stvoriti impuls koji sprječava alkoholizam. Ostavite ga kod kuće.</p>
    </div>
  </section>
</template>

<style scoped>
.packing-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.card h3 {
  margin-bottom: 0.8rem;
}

.mandatory {
  background: linear-gradient(120deg, rgba(231, 111, 81, 0.1), rgba(244, 201, 93, 0.15));
  border: 1px dashed var(--coral);
  border-radius: var(--radius);
  padding: 1.5rem 1.75rem;
}

.mandatory h3 {
  margin-bottom: 0.5rem;
}

.mandatory h3 span {
  color: var(--coral);
  font-weight: 500;
  font-size: 0.85rem;
}

.mandatory p {
  margin: 0;
}

@media (max-width: 780px) {
  .packing-grid {
    grid-template-columns: 1fr;
  }
}
</style>
