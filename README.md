# Landing Page Battesimo Nicolas 🎭

Landing page "one-page" per l'invito al battesimo di Nicolas, a tema Pinocchio.

## 🚀 Installazione e Avvio

```bash
# Installare le dipendenze
npm install

# Avviare il server di sviluppo
npm run dev

# Build per la produzione
npm run build
```

## 📝 Configurazioni da Completare

### 1. Immagine del Bambino
Nel file `src/components/HeroSection.vue`, sostituire l'URL placeholder con l'immagine scontornata di Nicolas:

```vue
<!-- Linea ~11 in HeroSection.vue -->
<img
  src="INSERISCI_QUI_URL_IMMAGINE_NICOLAS"
  alt="Nicolas"
  class="hero-image"
/>
```

### 2. Formspree Setup
Nel file `src/components/RsvpForm.vue`, sostituire `YOUR_UNIQUE_ID` con il tuo ID Formspree:

1. Vai su [https://formspree.io](https://formspree.io)
2. Crea un account gratuito
3. Crea un nuovo form
4. Copia il tuo Form ID
5. Sostituisci nell'action del form (linea ~11):

```vue
<form
  action="https://formspree.io/f/IL_TUO_ID_FORMSPREE"
  method="POST"
>
```

### 3. Dettagli Evento
Nel file `src/components/InfoSection.vue`, aggiorna i dettagli dell'evento:

- **Card DOVE** (linea ~37): Sostituisci il Lorem Ipsum con l'indirizzo della chiesa e location del rinfresco
- **Card RINFRESCO** (linea ~60): Sostituisci il Lorem Ipsum con i dettagli del ricevimento

### 4. Immagini Personaggi (Opzionale)
Se desideri cambiare le immagini dei personaggi di Pinocchio, modifica gli URL in `InfoSection.vue`:
- Card QUANDO: Pinocchio (linea ~18)
- Card DOVE: Geppetto (linea ~31)
- Card RINFRESCO: Fata Turchina (linea ~54)

## 🎨 Caratteristiche

- ✅ Design mobile-first ottimizzato per WhatsApp
- ✅ Animazioni smooth con Intersection Observer
- ✅ Tema Pinocchio elegante e giocoso
- ✅ Sfondo con texture legno
- ✅ Form di conferma presenza integrato con Formspree
- ✅ Completamente responsive (mobile, tablet, desktop)

## 📱 Tecnologie Utilizzate

- Vue 3 (Composition API)
- Vite
- CSS3 con Flexbox/Grid
- Intersection Observer API

## 🌐 Deploy

Per il deploy su piattaforme come Netlify, Vercel o GitHub Pages:

```bash
# Build del progetto
npm run build

# La cartella 'dist' conterrà i file pronti per il deploy
```

## 📄 Licenza

Progetto personale per l'invito al battesimo di Nicolas.
