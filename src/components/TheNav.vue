<script setup>
import { ref } from 'vue'

const links = [
  { href: '#hero', label: 'Početna' },
  { href: '#stvari', label: 'Stvari za ponijeti' },
  { href: '#prehrana', label: 'Prehrana' },
  { href: '#transport', label: 'Transport' },
  { href: '#sobe', label: 'Sobe' },
  { href: '#poslovi', label: 'Poslovi' },
  { href: '#aktivnosti', label: 'Aktivnosti' },
  { href: '#kontakt', label: 'Kontakt' }
]

const open = ref(false)

function close() {
  open.value = false
}
</script>

<template>
  <header class="nav">
    <div class="nav-inner">
      <a href="#hero" class="brand" @click="close"> Betina 2026</a>
      <button class="burger" @click="open = !open" :aria-expanded="open" aria-label="Izbornik">
        <span></span><span></span><span></span>
      </button>
      <nav class="links" :class="{ open }">
        <a v-for="l in links" :key="l.href" :href="l.href" @click="close">{{ l.label }}</a>
      </nav>
    </div>
  </header>
</template>

<style scoped>
.nav {
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(250, 246, 236, 0.85);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid rgba(11, 79, 108, 0.08);
}

.nav-inner {
  max-width: 1080px;
  margin: 0 auto;
  padding: 0.9rem 1.5rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.brand {
  font-family: var(--font-head);
  font-weight: 700;
  font-size: 1.2rem;
  color: var(--blue-deep);
  text-decoration: none;
}

.links {
  display: flex;
  gap: 1.4rem;
}

.links a {
  text-decoration: none;
  font-size: 0.92rem;
  font-weight: 500;
  color: var(--ink-soft);
  transition: color 0.15s ease;
}

.links a:hover {
  color: var(--coral);
}

.burger {
  display: none;
  flex-direction: column;
  gap: 4px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 0.4rem;
}

.burger span {
  width: 22px;
  height: 2px;
  background: var(--blue-deep);
  border-radius: 2px;
}

@media (max-width: 780px) {
  .burger {
    display: flex;
  }

  .links {
    position: absolute;
    top: 100%;
    left: 0;
    right: 0;
    background: var(--sand-light);
    flex-direction: column;
    gap: 0;
    max-height: 0;
    overflow: hidden;
    border-bottom: 1px solid rgba(11, 79, 108, 0.08);
    transition: max-height 0.25s ease;
  }

  .links.open {
    max-height: 400px;
  }

  .links a {
    padding: 0.9rem 1.5rem;
    border-top: 1px solid rgba(11, 79, 108, 0.06);
  }
}
</style>
