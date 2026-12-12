# Studio a tappe

Un'app per studiare che funziona come NotebookLM: carichi i tuoi file (PDF, Word, testo o foto delle pagine) e Gemini crea:

- una **roadmap** da seguire tappa per tappa;
- una **mappa** dei concetti;
- un'**interrogazione** a domande e risposte;
- **domande a sorpresa** che compaiono mentre studi;
- una chat **Chiedi** che risponde usando solo i tuoi file.

Ognuno usa la **propria chiave API di Google**, quindi i consumi sono suoi. Nel repository non c'è nessuna chiave.

---

## 1. Metterla online con GitHub Pages (una volta sola, lo fai tu)

1. Accedi a [github.com](https://github.com) (se non hai un account, crealo).
2. In alto a destra premi **+** → **New repository**. Come nome scrivi `studio-a-tappe`, lascialo **Public** e premi **Create repository**.
3. Nella pagina che compare premi il link **uploading an existing file**. Trascina questi 5 file: `index.html`, `manifest.webmanifest`, `icon-180.png`, `icon-192.png`, `icon-512.png`. Poi premi **Commit changes**.
4. Vai su **Settings** → **Pages**. In **Source** scegli **Deploy from a branch**, poi come branch **main** e come cartella **/ (root)**. Premi **Save**.
5. Dopo 1-2 minuti l'app è online all'indirizzo `https://TUONOMEUTENTE.github.io/studio-a-tappe/`. Manda questo link su WhatsApp.

Per aggiornare l'app basta ricaricare un nuovo `index.html` nello stesso repository.

---

## 2. Per i tuoi amici: come inserire la chiave API (2 minuti)

1. Apri il link dell'app.
2. Apri **Google AI Studio** (aistudio.google.com/app/apikey) e accedi con il tuo account Google.
3. Se compare, accetta i termini di servizio.
4. Premi **Create API key** («Crea chiave API»). Se ti chiede un progetto, va bene quello proposto.
5. Copia la chiave e incollala nell'app, poi premi **Salva e prova**. Quando compare «Funziona!» hai finito.

Da sapere:

- La chiave è gratuita nei limiti del piano gratuito di Google e non serve la carta di credito.
- La chiave resta solo sul dispositivo e viene inviata solo a Google. Non va data a nessuno.
- Con il piano gratuito Google può usare ciò che invii per migliorare i suoi prodotti, quindi non caricate documenti personali o riservati.
- Se compare un messaggio di limite raggiunto, si aspetta un minuto oppure si sceglie un modello «Flash-Lite» in **Impostazioni**.

---

## 3. Installarla su iPad e PC

- **iPad:** apri il link in **Safari** → tasto **Condividi** → **Aggiungi alla schermata Home**.
- **PC (Chrome o Edge):** apri il link → icona **Installa** nella barra degli indirizzi.

Quaderni e progressi restano salvati sul singolo dispositivo: iPad e PC non si sincronizzano tra loro.
