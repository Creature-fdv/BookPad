# BookPad

Un lettore di PDF che gira nel browser e trasforma un vecchio iPad in un lettore "stile Kindle": sfondo beige, testo scuro, niente animazioni e controlli ridotti al minimo.

Sito: https://nikolas8693-star.github.io/BookPad/

## Perché nasce

Ho un **iPad mini di prima generazione** fermo a **iOS 9.3.6**, l'ultima versione che può installare. È ancora un buon schermo per leggere, ma è stato lasciato indietro dal software: molte app moderne richiedono versioni di iOS più recenti e non si installano più, e anche le pagine web fatte con strumenti attuali spesso non partono, perché usano funzioni che il Safari di quell'epoca non conosce.

Invece di buttarlo, ho voluto riutilizzarlo come un lettore di libri. Il modello è un e-reader Kindle: pagina dal colore caldo, caratteri scuri ma non neri puri, un solo gesto per voltare pagina. BookPad è il risultato: una web app che funziona anche sul Safari di iOS 9 e, già che c'era, anche su iPhone e iPad più recenti.

Il primo tentativo era stato fatto con un generatore di app (Bolt), ma produceva codice moderno che iOS 9 non riesce a eseguire. Per questo il progetto è stato riscritto da zero come **un solo file HTML in JavaScript semplice (ES5)**, senza framework.

## Cosa fa

**Libreria**
- Griglia di libri con copertina e titolo.
- Per ogni libro: rinomina, cambia copertina (dalla galleria) ed elimina.
- Cestino: i libri eliminati restano 3 giorni e si possono ripristinare.
- Aggiunta dei PDF in tre modi:
  - incollando il **link diretto** a un PDF;
  - dal pulsante **"Libri del sito"**, che mostra i PDF elencati nella cartella `libri` di questo repository;
  - scegliendo un **file dal dispositivo**; il file viene salvato sul dispositivo e si apre anche senza connessione (su iOS 9 dipende dal selettore di file di Safari e potrebbe non funzionare).

**Lettore**
- Una pagina alla volta, a schermo intero.
- Sfondo beige (`#F4ECD8`) e testo antracite (`#2B2B2B`) applicati alle pagine del PDF, per affaticare meno la vista.
- Tocco sul bordo sinistro o destro per cambiare pagina; tocco al centro per mostrare o nascondere i comandi.
- Cambio pagina con un breve lampo scuro, come sull'inchiostro elettronico, senza animazioni.
- Zoom (100%, 125%, 150%, 200%), salto a una pagina, modalità **Notte** (sfondo nero e testo bianco caldo).
- Filtro luce calda sempre attivo e cursore di luminosità, con luminosità bassa di partenza.
- Ricorda l'ultima pagina letta di ogni libro.

## Come si usa

1. Apri il sito in Safari.
2. Per averlo come app: Condividi → **Aggiungi a Home**. Su iOS 9 l'icona può comparire solo dopo un riavvio dell'iPad.
3. Aggiungi un libro con il pulsante **+** (link o file) oppure da **Libri del sito**.
4. Tocca la copertina per leggere.

La libreria è salvata nel browser di ogni dispositivo: **iPad e iPhone non condividono i libri** tra loro. Cancellare i dati di Safari svuota la libreria.

## Struttura del repository

```
index.html            l'app (HTML, CSS e JavaScript in un solo file)
apple-touch-icon.png  icona per la schermata Home
pdfjs/                lettore PDF (PDF.js 2.0.943), due file
libri/                PDF da mostrare in "Libri del sito"
  elenco.txt          un nome di file PDF per riga
```

## Come aggiungere libri a "Libri del sito"

1. Carica il PDF nella cartella `libri` (Add file → Upload files). Usa nomi senza accenti, nel formato `Titolo_Autore.pdf`.
2. Aggiungi il nome esatto del file come nuova riga in `libri/elenco.txt` (testo semplice, codifica UTF-8).
3. Dopo uno o due minuti GitHub Pages aggiorna il sito.

## Scelte tecniche (per iOS 9)

- Solo HTML, CSS e JavaScript classico: niente framework, niente moduli, niente `fetch`, niente grafica a griglia CSS.
- PDF.js è in versione **2.0.943**, tenuta nella cartella `pdfjs/`. Le versioni più recenti non partono su iOS 9.
- Le pagine vengono disegnate una alla volta su un `<canvas>` e poi colorate pixel per pixel, per risparmiare memoria sul vecchio iPad (512 MB).
- Dati salvati con `localStorage` (libreria) e `IndexedDB` (file scelti dal dispositivo).

## Limiti noti

- Solo file **PDF**. EPUB e altri formati non sono supportati.
- L'app **non funziona senza connessione** su iPad mini con iOS 9: serve internet per aprirla. I file scelti dal dispositivo restano salvati.
- I link a PDF di altri siti funzionano solo se quel sito consente l'accesso da altre pagine (CORS). I file nella cartella `libri` funzionano sempre.
- Pensata per PDF con testo; per le scansioni il colore beige funziona, ma il testo resta quello dell'immagine.
- Nessuna sincronizzazione tra dispositivi.

## Licenze e crediti

- **PDF.js** è un progetto di Mozilla, rilasciato con licenza Apache 2.0.
- I libri della cartella `libri` che provengono da [Liber Liber](https://liberliber.it) sono distribuiti con licenza **Creative Commons Attribuzione - Non commerciale - Condividi allo stesso modo 4.0** (CC BY-NC-SA 4.0): uso non commerciale, con citazione della fonte e stessa licenza.
- Se aggiungi altri PDF a questo repository, controlla di averne il diritto: il repository è pubblico e chiunque può scaricarli.
