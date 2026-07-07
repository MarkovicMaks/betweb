<script setup>
import { ref } from 'vue'

const items = [
  'Stvari za plažu (ručnik, kupaći, naočale)',
  'Alkohol ',
  'Dobre tenisice — nećete svugdje moći u japankama',
  'Jedan komad tople odjeće (zna postati hladno za vrijeme oluje)',
  'Ručnik za tuširanje',
  'Alkohol ',
  'Lufti za plažu',
  'Sexy kupaće (samo za muške, ostali nose normalne badiće)',
  'Društvene igre — donesite svoje omiljene',
  'Kockice za D&D / 10 Candles',
  'Alkohol (da, opet je na popisu — uvijek nedostaje)',
  'Obranu za gležnjeve (boćanje je opasniji sport nego što izgleda)',
  'Krema za sunčanje (ozbiljno, ne zaboravite)',
  'Osobni lijekovi, ako nešto redovito pijete'
]

const checked = ref(items.map(() => false))
</script>

<template>
  <section id="stvari" class="section">
    <h2 class="section-title">Stvari za ponijeti</h2>
    <p class="section-lead">
      Posteljine ima dovoljno za sve, tako da ovdje samo popis stvari koje vrijedi
      strpati u torbu. Nisu sve stavke obavezne (osim jedne — vidi dolje).
    </p>

    <div class="card packing-card">
      <ul class="packing-list">
        <li v-for="(item, i) in items" :key="i">
          <label :class="{ checked: checked[i] }">
            <input type="checkbox" v-model="checked[i]" />
            <span>{{ item }}</span>
          </label>
        </li>
      </ul>
    </div>

    <div class="mandatory">
      <h3>Stvari za NE ponijeti <span>(obavezno)</span></h3>
      <p>Razlog za život — može stvoriti impuls koji sprječava alkoholizam. Ostavite ga kod kuće.</p>
    </div>
  </section>
</template>

<style scoped>
.packing-card {
  margin-bottom: 2rem;
}

.packing-list {
  list-style: none;
  margin: 0;
  padding: 0;
  columns: 2;
  column-gap: 2rem;
}

.packing-list li {
  break-inside: avoid;
}

.packing-list label {
  display: flex;
  align-items: flex-start;
  gap: 0.7rem;
  padding: 0.55rem 0;
  border-bottom: 1px dashed rgba(11, 79, 108, 0.12);
  cursor: pointer;
}

.packing-list li:last-child label {
  border-bottom: none;
}

.packing-list input[type='checkbox'] {
  flex-shrink: 0;
  width: 1.15rem;
  height: 1.15rem;
  margin-top: 0.15rem;
  accent-color: var(--coral);
  cursor: pointer;
}

.packing-list label.checked span {
  color: var(--ink-soft);
  text-decoration: line-through;
  text-decoration-color: var(--coral);
  opacity: 0.7;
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
  .packing-list {
    columns: 1;
  }
}
</style>
