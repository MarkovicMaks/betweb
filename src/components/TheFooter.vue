<script setup>
const year = new Date().getFullYear()
</script>

<template>
  <footer class="footer">
    <p>Maks More — vidimo se u Betini  &copy; {{ year }}</p>
  </footer>
</template>

<style scoped>
.footer {
  text-align: center;
  padding: 2rem 1.5rem 2.5rem;
  color: var(--ink-soft);
  font-size: 0.85rem;
}
</style>
