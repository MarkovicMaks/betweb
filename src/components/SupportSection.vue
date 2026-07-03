<script setup>
const phone = '091 136 99 42'
</script>

<template>
  <section id="kontakt" class="section">
    <span class="eyebrow">Trebate pomoć?</span>
    <h2 class="section-title">Customer support</h2>

    <div class="card support-card">
      <p class="phone-label">Za sva pitanja, probleme i hitne slučajeve:</p>
      <a :href="`tel:${phone.replace(/\s/g, '')}`" class="phone">{{ phone }}</a>
      <p class="disclaimer">
        Napomena: ne preuzimamo odgovornost za ozljede vezane uz gležnjeve (boćanje je
        opasnije nego što izgleda), niti za bilo kakve druge posljedice prekomjernog
        veselja. Sudjelovanje je dobrovoljno, zabava obavezna.
      </p>
    </div>
  </section>
</template>

<style scoped>
.support-card {
  text-align: center;
  max-width: 520px;
  margin: 0 auto;
}

.phone-label {
  margin-bottom: 0.4rem;
}

.phone {
  display: inline-block;
  font-family: var(--font-head);
  font-size: 2rem;
  font-weight: 600;
  color: var(--blue-deep);
  text-decoration: none;
  margin: 0.3rem 0 1.2rem;
}

.phone:hover {
  color: var(--coral);
}

.disclaimer {
  font-size: 0.82rem;
  color: var(--ink-soft);
  margin: 0;
}
</style>
