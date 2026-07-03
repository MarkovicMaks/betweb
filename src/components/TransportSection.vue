<script setup>
const busInfo = [
  { label: 'Polazak', value: 'Zagreb, Autobusni kolodvor' },
  { label: 'Dolazak', value: 'Betina / Murter (ili Vodice, uz presjedanje)' },
  { label: 'Linija', value: 'Direktna linija Zagreb – Murter (sezonska, ljeti)' },
  { label: 'Dogovor', value: 'Tko ide busom, javi se u grupu da se svi usklade oko termina' }
]
</script>

<template>
  <section id="transport" class="section">
    <span class="eyebrow">Kako do Betine</span>
    <h2 class="section-title">Transport</h2>
    <p class="section-lead">
      Domaćin stiže ranije da sve pripremi prije dolaska ekipe, tako da se za prijevoz
      dogovorite međusobno. Postoji direktna autobusna linija iz Zagreba — preporuka je
      da se svi koji njome putuju usklade oko termina. Flix busevi ne stanu u Betini, 
      pa ćete morati se malo prošteati od murtera.
    </p>

    <div class="transport-grid">
      <div class="card">
        <h3>Bus iz Zagreba</h3>
        <dl>
          <div v-for="row in busInfo" :key="row.label" class="row">
            <dt>{{ row.label }}</dt>
            <dd>{{ row.value }}</dd>
          </div>
        </dl>
      </div>

      <div class="card note">
        <h3>Dolazak autom?</h3>
        <p>
          Parkiranje je udalje od kuće, kod marine ali bi ga trebalo biti dosta samo parkirajte se dublje unutra kako nebi dobili kaznu(pauk uzme sam onak prva 3 auta).
        </p>
      </div>
    </div>
  </section>
</template>

<style scoped>
.transport-grid {
  display: grid;
  grid-template-columns: 1.2fr 1fr;
  gap: 1.5rem;
}

dl {
  margin: 0;
}

.row {
  display: flex;
  justify-content: space-between;
  gap: 1rem;
  padding: 0.6rem 0;
  border-bottom: 1px solid rgba(11, 79, 108, 0.08);
}

.row:last-child {
  border-bottom: none;
}

dt {
  font-weight: 600;
  color: var(--blue-deep);
  font-size: 0.9rem;
}

dd {
  margin: 0;
  text-align: right;
  color: var(--ink-soft);
  font-size: 0.9rem;
}

.note {
  background: linear-gradient(135deg, rgba(127, 200, 217, 0.15), rgba(11, 79, 108, 0.05));
}

.note p {
  margin: 0;
}

@media (max-width: 780px) {
  .transport-grid {
    grid-template-columns: 1fr;
  }

  .row {
    flex-direction: column;
    gap: 0.2rem;
  }

  dd {
    text-align: left;
  }
}
</style>
