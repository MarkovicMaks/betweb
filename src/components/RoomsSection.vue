<script setup>
const rooms = [
  {
    name: 'Soba 1 (kat)',
    tag: 'Parovi',
    people: ['Klara Pauletić', 'Vito Čakalo']
  },
  {
    name: 'Soba 2 (kat)',
    tag: '',
    people: ['Adrian Pavelić', 'Dorian Bager', 'Matej Sitarić']
  },
  {
    name: 'Soba 3 (kat)',
    tag: '',
    people: ['Vinko Milotić', 'Nikola Dolić', 'Karlo Marćetić']
  },
  {
    name: 'Prizemlje',
    tag: 'Dnevni boravak',
    people: ['Ana-Marija Klekovec', 'Paula Škaro', 'Vilim Šmic', 'Lea Brom']
  }
]
</script>

<template>
  <section id="sobe" class="section section-alt">
    <span class="eyebrow">Gdje tko spava</span>
    <h2 class="section-title">Sobe</h2>
    <p class="section-lead">
      Trenutačni raspored soba — postoji šansa da dođe do manjih promjena kad se
      skupe svi dolasci. Na katu i u prizemlju ima klima, tri kupaonice i vanjski
      tuš za nakon plaže.
    </p>

    <div class="rooms-grid">
      <div class="card room" v-for="room in rooms" :key="room.name">
        <div class="room-head">
          <h3>{{ room.name }}</h3>
          <span v-if="room.tag" class="tag">{{ room.tag }}</span>
        </div>
        <ul class="room-people">
          <li v-for="p in room.people" :key="p">{{ p }}</li>
        </ul>
      </div>
    </div>
  </section>
</template>

<style scoped>
.rooms-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1.5rem;
}

.room-head {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  margin-bottom: 0.9rem;
}

.room-head h3 {
  margin: 0;
}

.tag {
  font-size: 0.72rem;
  font-weight: 600;
  color: var(--blue-mid);
  background: rgba(28, 124, 156, 0.12);
  padding: 0.25em 0.7em;
  border-radius: 999px;
}

.room-people {
  list-style: none;
  padding: 0;
}

.room-people li {
  padding: 0.4rem 0;
  border-bottom: 1px dashed rgba(11, 79, 108, 0.12);
}

.room-people li:last-child {
  border-bottom: none;
}

@media (max-width: 780px) {
  .rooms-grid {
    grid-template-columns: 1fr;
  }
}
</style>
