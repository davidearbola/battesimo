<script setup>
import { onMounted, onUnmounted } from 'vue';
import HeroSection from './components/HeroSection.vue';
import InfoSection from './components/InfoSection.vue';
import RsvpForm from './components/RsvpForm.vue';
import backgroundImage from './assets/images/backgroun-pinocchio.png';

// Imposta la variabile CSS sul root al mount del componente
onMounted(() => {
  document.documentElement.style.setProperty('--bg-image', `url(${backgroundImage})`);
});

// Cleanup al unmount
onUnmounted(() => {
  document.documentElement.style.removeProperty('--bg-image');
});
</script>

<template>
  <div class="app">
    <HeroSection />
    <InfoSection />
    <RsvpForm />
  </div>
</template>

<style>
/* Reset e stili globali */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  line-height: 1.6;
  color: #333;
  position: relative;
  background-color: #f5f0e8;
}

body::before {
  content: '';
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: var(--bg-image);
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  opacity: 0.15;
  z-index: -1;
}

.app {
  min-height: 100vh;
  width: 100%;
}

/* Stili per i titoli con font calligrafico */
h1,
h2,
h3 {
  font-family: 'Georgia', 'Times New Roman', serif;
}
</style>
