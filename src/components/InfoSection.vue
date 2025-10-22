<template>
  <section class="info-section">
    <div class="container">
      <!-- Card 1: QUANDO -->
      <div
        ref="card1"
        class="info-card"
        :class="{ 'is-visible': card1Visible }"
      >
        <div class="card-image">
          <img
            :src="pinocchio1"
            alt="Pinocchio"
          />
        </div>
        <div class="card-content">
          <h3 class="card-title">QUANDO</h3>
          <p class="card-description">Domenica 16 Novembre 2025</p>
          <p class="card-description">Alle ore 16:00</p>
        </div>
      </div>

      <!-- Card 2: DOVE -->
      <div
        ref="card2"
        class="info-card info-card-reverse"
        :class="{ 'is-visible': card2Visible }"
      >
        <div class="card-image">
          <img
            :src="pinocchio2"
            alt="Pinocchio"
          />
        </div>
        <div class="card-content">
          <h3 class="card-title">DOVE</h3>
          <p class="card-description">
            La cerimonia si terrà presso il "Convento dei Frati Minori"
          </p>
          <p class="card-description">
            Indirizzo: Piazzetta Padre Gentile Mora, 1, Busto Arsizio
          </p>
          <p class="card-description">
            <a href="https://maps.app.goo.gl/eCx8aXxsdun29J8v8" target="_blank">Apri in Google Maps</a>
          </p>
        </div>
      </div>

      <!-- Card 3: RINFRESCO -->
      <div
      ref="card3"
      class="info-card"
      :class="{ 'is-visible': card3Visible }"
      >
      <div class="card-image">
        <img
        :src="pinocchio3"
        alt="Pinocchio"
        />
      </div>
      <div class="card-content">
        <h3 class="card-title">RINFRESCO</h3>
        <p class="card-description">
          A seguire si terrà un piccolo rinfresco presso la saletta "Spazio libero"
        </p>
        <p class="card-description">
          Indirizzo: Viale Lombardia, 18A, Busto Arsizio
        </p>
        <p class="card-description">
          <a href="https://maps.app.goo.gl/M5KJCFfSABg7ZqgRA" target="_blank">Apri in Google Maps</a>
        </p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import pinocchio1 from '../assets/images/pinocchio1.png';
import pinocchio2 from '../assets/images/pinocchio2.png';
import pinocchio3 from '../assets/images/pinocchio3.png';

// Refs per le card
const card1 = ref(null);
const card2 = ref(null);
const card3 = ref(null);

// Stato di visibilità delle card
const card1Visible = ref(false);
const card2Visible = ref(false);
const card3Visible = ref(false);

let observer = null;

onMounted(() => {
  // Configurazione dell'Intersection Observer
  // Questo API rileva quando gli elementi entrano nella viewport
  const options = {
    root: null, // viewport del browser
    rootMargin: '0px',
    threshold: 0.2, // trigger quando il 20% dell'elemento è visibile
  };

  // Callback eseguita quando un elemento diventa visibile
  const callback = (entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        // Determina quale card è diventata visibile
        if (entry.target === card1.value) {
          card1Visible.value = true;
        } else if (entry.target === card2.value) {
          card2Visible.value = true;
        } else if (entry.target === card3.value) {
          card3Visible.value = true;
        }
      }
    });
  };

  // Crea l'observer
  observer = new IntersectionObserver(callback, options);

  // Osserva tutte le card
  if (card1.value) observer.observe(card1.value);
  if (card2.value) observer.observe(card2.value);
  if (card3.value) observer.observe(card3.value);
});

// Cleanup quando il componente viene smontato
onUnmounted(() => {
  if (observer) {
    observer.disconnect();
  }
});
</script>

<style scoped>
.info-section {
  padding: 4rem 1rem;
}

.container {
  max-width: 1000px;
  margin: 0 auto;
}

.info-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 4rem;
  padding: 2rem;
  border-radius: 20px;

  /* Stato iniziale per l'animazione */
  opacity: 0;
  transform: translateX(-50px);
  transition: all 0.8s ease-out;
}

/* Card con immagine a destra (reverse) */
.info-card-reverse {
  transform: translateX(50px);
}

/* Stato visibile dell'animazione */
.info-card.is-visible {
  opacity: 1;
  transform: translateX(0);
}

.card-image {
  width: 100%;
  max-width: 200px;
  margin-bottom: 1.5rem;
  display: flex;
  justify-content: center;
  align-items: center;
}

.card-image img {
  width: 100%;
  height: auto;
  object-fit: contain;
  filter: drop-shadow(0 5px 10px rgba(0, 0, 0, 0.15));
}

.card-content {
  width: 100%;
  text-align: center;
}

.card-title {
  font-size: 2rem;
  color: #5A4A3A;
  margin-bottom: 1rem;
  font-weight: 700;
  letter-spacing: 0.1em;
}

.card-description {
  font-size: 1.1rem;
  color: #6B5B4A;
  line-height: 1.6;
}

/* Layout tablet e desktop */
@media (min-width: 768px) {
  .info-card {
    flex-direction: row;
    gap: 2rem;
    padding: 3rem;
  }

  /* Alterna la posizione dell'immagine */
  .info-card-reverse {
    flex-direction: row-reverse;
  }

  .card-image {
    width: 40%;
    max-width: 250px;
    margin-bottom: 0;
  }

  .card-content {
    width: 60%;
    text-align: left;
  }

  .info-card-reverse .card-content {
    text-align: right;
  }

  .card-title {
    font-size: 2.5rem;
  }

  .card-description {
    font-size: 1.2rem;
  }
}

/* Desktop large */
@media (min-width: 1024px) {
  .info-section {
    padding: 6rem 2rem;
  }

  .info-card {
    padding: 4rem;
  }

  .card-image {
    max-width: 300px;
  }
}
</style>
