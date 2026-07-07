<script setup>
const columns = ['Kuhanje', 'Suđe', 'Bankari',]

const rows = [
  { name: 'Adrian Pavelić', marks: [false, true, false, ] },
  { name: 'Matej Sitarić', marks: [false, false, true, ] },
  { name: 'Nikola Dolić', marks: [false, true, false, ] },
  { name: 'Ana-Marija Klekovec', marks: [false, false, true, ] },
  { name: 'Karlo Marćetić', marks: [true, false, false, ] },
]
</script>

<template>
  <section id="poslovi" class="section">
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
            <th v-for="c in columns" :key="c" class="check-head">{{ c }}</th>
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
  </section>
</template>

<style scoped>
.footnote {
  margin-top: 1.2rem;
  font-size: 0.85rem;
  color: var(--ink-soft);
}
</style>
