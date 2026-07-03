<script setup>
import TheNav from './components/TheNav.vue'
import HeroSection from './components/HeroSection.vue'
import PackingSection from './components/PackingSection.vue'
import FoodSection from './components/FoodSection.vue'
import TransportSection from './components/TransportSection.vue'
import RoomsSection from './components/RoomsSection.vue'
import ChoresSection from './components/ChoresSection.vue'
import ActivitiesSection from './components/ActivitiesSection.vue'
import SupportSection from './components/SupportSection.vue'
import TheFooter from './components/TheFooter.vue'
</script>

<template>
  <TheNav />
  <main>
    <HeroSection />
    <PackingSection />
    <FoodSection />
    <TransportSection />
    <RoomsSection />
    <ChoresSection />
    <ActivitiesSection />
    <SupportSection />
  </main>
  <TheFooter />
</template>
