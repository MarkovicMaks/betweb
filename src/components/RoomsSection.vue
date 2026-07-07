<script setup>
</script>

<template>
  <section id="sobe" class="section section-alt">
    <span class="eyebrow">Gdje tko spava</span>
    <h2 class="section-title">Sobe</h2>
    <p class="section-lead">
      Tlocrt kuće po katovima — postoji šansa da dođe do manjih promjena kad se
      skupe svi dolasci. Na katu i u prizemlju ima klima, tri kupaonice i vanjski
      tuš za nakon plaže.
    </p>

    <div class="card floorplan">
      <img src="/tlocrt.svg" alt="Tlocrt kuće s rasporedom soba po katovima" />
    </div>
  </section>
</template>

<style scoped>
.floorplan {
  display: flex;
  justify-content: center;
  padding: 1.5rem;
  background: var(--sand);
}

.floorplan img {
  width: 100%;
  height: auto;
  max-width: 900px;
}
</style>
