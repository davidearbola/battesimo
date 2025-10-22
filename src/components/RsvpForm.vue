<template>
  <section class="rsvp-section">
    <div class="container">
      <h2 class="section-title">Conferma la tua presenza</h2>

      <!-- Form -->
      <form
        v-if="!formSubmitted"
        class="rsvp-form"
        action="https://formspree.io/f/xnngkvqv"
        method="POST"
        @submit="handleSubmit"
      >
        <!-- Nome -->
        <div class="form-group">
          <label for="nome" class="form-label">Nome *</label>
          <input
            id="nome"
            v-model="formData.nome"
            type="text"
            name="nome"
            class="form-input"
            required
            placeholder="Inserisci il tuo nome"
          />
        </div>

        <!-- Cognome -->
        <div class="form-group">
          <label for="cognome" class="form-label">Cognome *</label>
          <input
            id="cognome"
            v-model="formData.cognome"
            type="text"
            name="cognome"
            class="form-input"
            required
            placeholder="Inserisci il tuo cognome"
          />
        </div>

        <!-- Numero di partecipanti -->
        <div class="form-group">
          <label for="partecipanti" class="form-label"
            >Numero di partecipanti *</label
          >
          <input
            id="partecipanti"
            v-model.number="formData.partecipanti"
            type="number"
            name="partecipanti"
            class="form-input"
            required
            min="1"
            placeholder="Quante persone parteciperanno?"
          />
        </div>

        <!-- Bottone Submit -->
        <button type="submit" class="submit-button">Conferma Presenza</button>
      </form>

      <!-- Messaggio di ringraziamento -->
      <div v-else class="thank-you-message">
        <div class="thank-you-icon">✓</div>
        <h3 class="thank-you-title">Grazie per aver confermato!</h3>
        <p class="thank-you-text">
          Non vediamo l'ora di celebrare insieme questo momento speciale.
        </p>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, reactive } from 'vue';

// Dati del form
const formData = reactive({
  nome: '',
  cognome: '',
  partecipanti: 1,
});

// Stato di invio del form
const formSubmitted = ref(false);

// Gestione dell'invio del form
const handleSubmit = (event) => {
  // Il form verrà inviato naturalmente a Formspree tramite POST
  // Dopo l'invio mostriamo il messaggio di ringraziamento
  // Nota: con Formspree il form viene realmente inviato, quindi non preventDefault
  // ma per mostrare il messaggio di ringraziamento usiamo un timeout
  event.preventDefault();

  // Invio effettivo del form tramite fetch
  const form = event.target;
  const formDataToSend = new FormData(form);

  fetch(form.action, {
    method: form.method,
    body: formDataToSend,
    headers: {
      Accept: 'application/json',
    },
  })
    .then((response) => {
      if (response.ok) {
        formSubmitted.value = true;
        // Reset del form
        formData.nome = '';
        formData.cognome = '';
        formData.partecipanti = 1;
      } else {
        alert('Si è verificato un errore. Riprova più tardi.');
      }
    })
    .catch(() => {
      alert('Si è verificato un errore. Riprova più tardi.');
    });
};
</script>

<style scoped>
.rsvp-section {
  padding: 4rem 1rem;
}

.container {
  max-width: 600px;
  margin: 0 auto;
}

.section-title {
  text-align: center;
  font-size: clamp(2rem, 5vw, 3rem);
  color: #5A4A3A;
  margin-bottom: 2rem;
  font-weight: 700;
  text-shadow: 2px 2px 4px rgba(255, 255, 255, 0.5);
}

.rsvp-form {
  background: white;
  padding: 2rem;
  border-radius: 20px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
}

.form-group {
  margin-bottom: 1.5rem;
}

.form-label {
  display: block;
  font-size: 1rem;
  color: #5a4a3a;
  margin-bottom: 0.5rem;
  font-weight: 600;
}

.form-input {
  width: 100%;
  padding: 0.875rem 1rem;
  font-size: 1rem;
  border: 2px solid #e0d5c7;
  border-radius: 10px;
  transition: all 0.3s ease;
  font-family: inherit;
  box-sizing: border-box;
}

.form-input:focus {
  outline: none;
  border-color: #4a90e2;
  box-shadow: 0 0 0 3px rgba(74, 144, 226, 0.1);
}

.form-input::placeholder {
  color: #aaa;
}

.submit-button {
  width: 100%;
  padding: 1rem 2rem;
  font-size: 1.2rem;
  font-weight: 700;
  color: white;
  background: linear-gradient(135deg, #8B6F47 0%, #6B5538 100%);
  border: none;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 5px 15px rgba(139, 111, 71, 0.3);
  margin-top: 1rem;
}

.submit-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 7px 20px rgba(139, 111, 71, 0.4);
}

.submit-button:active {
  transform: translateY(0);
}

/* Messaggio di ringraziamento */
.thank-you-message {
  background: white;
  padding: 3rem 2rem;
  border-radius: 20px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
  text-align: center;
}

.thank-you-icon {
  width: 80px;
  height: 80px;
  margin: 0 auto 1.5rem;
  background: #4caf50;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 3rem;
  color: white;
  font-weight: bold;
}

.thank-you-title {
  font-size: 2rem;
  color: #5a4a3a;
  margin-bottom: 1rem;
  font-weight: 700;
}

.thank-you-text {
  font-size: 1.1rem;
  color: #6b5b4a;
  line-height: 1.6;
}

/* Tablet e desktop */
@media (min-width: 768px) {
  .rsvp-form,
  .thank-you-message {
    padding: 3rem;
  }

  .rsvp-section {
    padding: 6rem 2rem;
  }
}
</style>
