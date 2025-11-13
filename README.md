# Curriculum Vitae - Pagina di Presentazione

Una pagina web moderna e responsive per presentare il tuo Curriculum Vitae, ottimizzata per essere hostata su GitHub Pages.

## 🚀 Caratteristiche

- **Design Moderno e Responsive**: Si adatta perfettamente a desktop, tablet e dispositivi mobili
- **Animazioni Fluide**: Transizioni e animazioni per un'esperienza utente coinvolgente
- **Navigazione Smooth**: Scroll fluido tra le sezioni con menu mobile
- **Sezioni Complete**: 
  - Home/Hero con foto profilo
  - Chi Sono (About)
  - Esperienza Professionale con timeline
  - Formazione/Educazione
  - Competenze (tecniche e trasversali)
  - Contatti con form
- **SEO Friendly**: Meta tag ottimizzati per i motori di ricerca
- **GitHub Pages Ready**: Pronta per essere pubblicata su GitHub Pages

## 📁 Struttura dei File

```
cv-website/
│
├── index.html          # Struttura principale della pagina
├── style.css          # Stili e layout
├── script.js          # Interattività e animazioni
└── README.md          # Questo file
```

## 🛠️ Installazione e Configurazione

### 1. Personalizza i Contenuti

Apri `index.html` e personalizza:

- **Immagine profilo**: Sostituisci `https://via.placeholder.com/200` con il percorso della tua foto
- **Nome e Cognome**: Modifica "Nome Cognome" con il tuo nome
- **Professione**: Aggiorna "Professione / Ruolo" con il tuo titolo
- **Sezione About**: Scrivi la tua biografia professionale
- **Esperienza**: Aggiungi le tue esperienze lavorative
- **Formazione**: Inserisci i tuoi titoli di studio
- **Competenze**: Modifica le competenze e i livelli (cambia i valori `width` nelle barre)
- **Contatti**: Aggiorna email, telefono, località e link social

### 2. Personalizza i Colori (Opzionale)

In `style.css`, modifica le variabili CSS all'inizio del file:

```css
:root {
    --primary-color: #2c3e50;      /* Colore primario */
    --secondary-color: #3498db;    /* Colore secondario */
    --accent-color: #e74c3c;       /* Colore accent */
    /* ... */
}
```

### 3. Aggiungi il CV PDF

Crea o aggiungi il tuo CV in formato PDF nella cartella principale con il nome `cv.pdf`, oppure aggiorna il link nel pulsante "Scarica CV".

## 📤 Pubblicazione su GitHub Pages

### Metodo 1: Repository Personale

1. Crea un nuovo repository su GitHub con il nome: `username.github.io` (sostituisci `username` con il tuo username GitHub)
2. Carica tutti i file nel repository
3. Vai su Settings → Pages
4. Seleziona il branch `main` e la cartella `/ (root)`
5. Clicca Save
6. La tua pagina sarà disponibile su `https://username.github.io`

### Metodo 2: Repository Progetto

1. Crea un nuovo repository (es: `cv-website`)
2. Carica tutti i file
3. Vai su Settings → Pages
4. Seleziona il branch `main` e la cartella `/ (root)`
5. Clicca Save
6. La tua pagina sarà disponibile su `https://username.github.io/cv-website`

## 📧 Configurazione Form Contatti

Il form contatti attualmente mostra solo un messaggio di conferma. Per renderlo funzionale, puoi usare uno di questi servizi:

### Opzione 1: Formspree (Consigliato)

1. Vai su [formspree.io](https://formspree.io)
2. Crea un account gratuito
3. Crea un nuovo form e ottieni il tuo Form ID
4. In `script.js`, decomment le righe del codice Formspree e sostituisci `YOUR_FORM_ID`

### Opzione 2: EmailJS

1. Registrati su [emailjs.com](https://www.emailjs.com/)
2. Configura il servizio email
3. Integra il codice fornito in `script.js`

### Opzione 3: Backend Personalizzato

Crea il tuo backend con Node.js, PHP, Python, ecc. e aggiorna il codice del form di conseguenza.

## 🎨 Personalizzazioni Avanzate

### Cambiare Font

Aggiungi un Google Font nel `<head>` di `index.html`:

```html
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
```

Poi in `style.css`:

```css
body {
    font-family: 'Poppins', sans-serif;
}
```

### Aggiungere Nuove Sezioni

Puoi aggiungere sezioni come Portfolio, Certificazioni, Pubblicazioni, ecc. seguendo la struttura HTML esistente.

### Aggiungere Icone

Usa Font Awesome o altra libreria di icone. Aggiungi nel `<head>`:

```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
```

## 📱 Test Responsività

Testa la pagina su diversi dispositivi:

- Desktop (1920px, 1366px, 1024px)
- Tablet (768px)
- Mobile (375px, 414px)

Usa gli strumenti per sviluppatori del browser (F12) per testare diversi viewport.

## 🔍 SEO e Performance

- Ottimizza le immagini (usa formati WebP quando possibile)
- Aggiungi meta tag OpenGraph per i social media
- Considera l'aggiunta di Google Analytics
- Usa Lighthouse per verificare performance e accessibilità

## 📄 Licenza

Questo template è libero da utilizzare per progetti personali e commerciali.

## 🤝 Supporto

Per problemi o domande, apri una issue nel repository.

---

**Buona fortuna con la tua presentazione professionale! 🎉**
