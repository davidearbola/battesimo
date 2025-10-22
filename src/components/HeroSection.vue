<template>
  <section class="hero-section">
    <div class="hero-content">
      <h1 class="hero-title">
        <span class="typing-text">{{ displayedTitle }}</span>
        <span v-if="showTitleCursor" class="cursor">|</span>
      </h1>
      <h2 v-if="showName" class="hero-name">
        <span class="typing-text">{{ displayedName }}</span>
        <span v-if="showNameCursor" class="cursor">|</span>
      </h2>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue';

// Testi da animare
const fullTitle = 'Sei Invitato al Battesimo di';
const fullName = 'Nicolas';

// Stato dell'animazione
const displayedTitle = ref('');
const displayedName = ref('');
const showTitleCursor = ref(true);
const showNameCursor = ref(false);
const showName = ref(false);

// Funzione per l'effetto typing
const typeText = (text, displayRef, cursorRef, onComplete) => {
  let index = 0;
  const interval = setInterval(() => {
    if (index < text.length) {
      displayRef.value += text.charAt(index);
      index++;
    } else {
      clearInterval(interval);
      // Nascondi il cursore dopo un breve delay
      setTimeout(() => {
        cursorRef.value = false;
        if (onComplete) onComplete();
      }, 300);
    }
  }, 80); // Velocità di digitazione (ms per carattere)
};

onMounted(() => {
  // Avvia l'animazione del titolo
  setTimeout(() => {
    typeText(fullTitle, displayedTitle, showTitleCursor, () => {
      // Quando il titolo è completo, mostra e anima il nome
      showName.value = true;
      showNameCursor.value = true;
      setTimeout(() => {
        typeText(fullName, displayedName, showNameCursor);
      }, 200);
    });
  }, 500); // Delay iniziale
});
</script>

<style scoped>
.hero-section {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1rem;
  text-align: center;
}

.hero-content {
  max-width: 800px;
  width: 100%;
}

.hero-title {
  font-size: clamp(1.5rem, 5vw, 2.5rem);
  color: #5A4A3A;
  margin-bottom: 2rem;
  font-weight: 400;
  letter-spacing: 0.05em;
  min-height: 3rem;
}

.hero-name {
  font-family: 'Brush Script MT', cursive, 'Georgia', serif;
  font-size: clamp(3rem, 10vw, 6rem);
  color: #8B6F47;
  margin-top: 1rem;
  font-weight: 700;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
  min-height: 5rem;
}

.typing-text {
  display: inline-block;
}

.cursor {
  display: inline-block;
  font-weight: 400;
  animation: blink 1s infinite;
  margin-left: 2px;
}

@keyframes blink {
  0%, 50% {
    opacity: 1;
  }
  51%, 100% {
    opacity: 0;
  }
}
</style>
