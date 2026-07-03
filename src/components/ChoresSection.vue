<script setup>
const columns = ['Kuhanje', 'Suđe', 'Čiščenje', 'Bankari']

const rows = [
  { name: 'Klara Pauletić', marks: [false, true, false, false, false, false] },
  { name: 'Vito Čakalo', marks: [true, false, false, false, false, false] },
  { name: 'Adrian Pavelić', marks: [false, false, false, true, false, false] },
  { name: 'Dorian Bager', marks: [false, false, true, false, false, false] },
  { name: 'Matej Sitarić', marks: [false, false, false, false, true, false] },
  { name: 'Vinko Milotić', marks: [false, true, false, false, false, false] },
  { name: 'Nikola Dolić', marks: [false, false, false, false, false, true] },
  { name: 'Ana-Marija Klekovec', marks: [true, false, false, false, false, false] },
  { name: 'Karlo Marćetić', marks: [false, false, false, true, false, false] },
  { name: 'Paula Škaro', marks: [false, true, false, false, true, false] },
  { name: 'Vilim Šmic', marks: [false, false, true, false, false, false] },
  { name: 'Lea Brom', marks: [true, false, false, false, false, false] }
]
</script>

<template>
  <section id="poslovi" class="section">
    <span class="eyebrow">Podjela obaveza</span>
    <h2 class="section-title">Raspored poslova</h2>
    <p class="section-lead">
      Trudili smo se svima dodijeliti poslove koje su htjeli — nitko nije dobio nešto
      što je ocijenio ispod 3. Ako ipak ne paše, javite se pa se dogovorimo (vidi
      <a href="#aktivnosti">Aktivnosti</a> za alternativu — šala).
    </p>

    <div class="table-scroll">
      <table>
        <thead>
          <tr>
            <th>Ime</th>
            <th v-for="c in columns" :key="c">{{ c }}</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="row in rows" :key="row.name">
            <td>{{ row.name }}</td>
            <td v-for="(m, i) in row.marks" :key="i" class="check">{{ m ? '✓' : '' }}</td>
          </tr>
        </tbody>
      </table>
    </div>

    <p class="footnote">
      *Osobe pod "Generalno" nisu službeni čistači — ali očekujemo od svih da pomognu
      s čišćenjem kad zatreba.<br />
      **Enforcement = osoba zadužena da nas sve podsjeti da smo nešto obećali
      pospremiti.
    </p>
  </section>
</template>

<style scoped>
.footnote {
  margin-top: 1.2rem;
  font-size: 0.85rem;
  color: var(--ink-soft);
}
</style>
