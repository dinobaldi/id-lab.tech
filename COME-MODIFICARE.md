# Come modificare id-lab.tech

Il sito si costruisce da solo: GitHub Pages legge i file di questo repository e, circa un minuto dopo ogni
modifica, **https://id-lab.tech** è aggiornato. Non serve installare niente: basta il browser.

## Primo accesso

Arriva una mail da GitHub con l'invito al repository **dinobaldi/id-lab.tech**: premi «View invitation» e poi
«Accept invitation» (oppure apri https://github.com/dinobaldi/id-lab.tech/invitations). Da quel momento puoi
modificare i file direttamente dal sito di GitHub.

## Dove sta cosa

| Cosa | File |
|---|---|
| un progetto (scheda, abstract, link, immagini) | `_progetti/<nome>.md` |
| un articolo (abstract con la sua pagina e il link per leggerlo) | `_articoli/<nome>.md` |
| i temi degli articoli (titolo e riga di spiegazione) | `_data/temi.yml` |
| la striscia «Galleria» sotto Labellula | `_data/galleria.yml` |
| il riquadro «Ascolta il podcast» | `_data/podcast.yml` |
| le persone di «Chi siamo» | `_data/persone.yml` |
| immagini e loghi | cartella `img/` |
| il modello per un progetto nuovo | `modello-progetto.md` |
| il modello per un articolo nuovo | `modello-articolo.md` |
| grafica (colori, spazi) | `assets/stile.css` |
| struttura della pagina | `index.html` (di solito non serve toccarlo) |

## Modificare un progetto
1. Apri il file del progetto in `_progetti/` su github.com e premi la **matita** (✏️ «Edit this file»).
2. Cambia i testi. La parte tra le due righe `---` sono i campi (nome, motto, link…); sotto c'è l'abstract.
3. Premi **Commit changes…**, scrivi due parole su cosa hai cambiato e conferma.
4. Dopo un minuto ricarica id-lab.tech. Lo stato della costruzione si vede nella scheda **Actions** del repository
   (pallino verde = pubblicato; rosso = c'è un errore, e il sito resta com'era).

## Aggiungere un progetto
1. Apri `modello-progetto.md`, copia tutto il testo.
2. Vai nella cartella `_progetti`, **Add file → Create new file**, chiamalo per esempio `mio-progetto.md` e incolla.
3. Compila i campi e l'abstract, scegli `ordine` (la posizione) e `colore`.
4. Le immagini: cartella `img/` → **Add file → Upload files**. Nel progetto scrivi `img/nome-del-file.jpg`.
   Meglio JPG larghi circa 1200 px (pesano poco); per i loghi va bene anche SVG o PNG quadrato.
5. Aggiungi il tuo nome e i tuoi progetti in `_data/persone.yml`.

## Aggiungere un articolo
1. Apri `modello-articolo.md`, copia tutto il testo.
2. Nella cartella `_articoli` crea un file nuovo (per esempio `mio-articolo.md`) e incolla: il nome del file diventa
   l'indirizzo, `id-lab.tech/articoli/mio-articolo/`.
3. Scegli il **tema**: decide in quale gruppo della home compare l'articolo. I temi sono in `_data/temi.yml`:
   `archivio` (Archivio fotografico, Labellula), `astrofotografia`, `hardware` (Hardware e stampa 3D).
   Dentro ogni tema decide il campo `ordine` (10, 20, 30…): segue l'ordine del sito del progetto,
   cioè le sezioni di Nottola o l'elenco articoli di labellula.it. Ogni articolo deve averlo.
4. Per un tema nuovo aggiungi un blocco in `_data/temi.yml` (tema, titolo, testo): compare da solo nella home,
   appena c'è almeno un articolo. Un articolo senza tema, o con un tema non in elenco, finisce in «Altri articoli».

## Le sezioni di un progetto e la galleria
- Un progetto può mostrare le sue pagine come **tessere** con immagine (campo `pagine`, come la cupola) oppure come
  **sezioni**, una riga ciascuna con una frase e i link (campo `sezioni`, come Nottola). Il modello li ha entrambi.
- La striscia **Galleria** si cambia in `_data/galleria.yml`: titolo, testo, link e le foto (immagine verticale
  larga circa 420 px in `img/`, nome dell'oggetto, tempo di stack, link alla foto). `dopo_il_progetto` dice
  sotto quale progetto compare.

## Le tre regole per non rompere niente
- **Gli spazi contano** nei campi: i rientri vanno fatti con 2 spazi, mai con il tasto Tab.
- Se un testo contiene **due punti** (`:`) o inizia con un simbolo, mettilo tra virgolette: `motto: "Così: funziona"`.
- Si sbaglia senza paura: ogni versione resta nella cronologia (**History**) e si torna indietro in un attimo.

## Per chi vuole di più
- Il pulsante **.** (il tasto punto) su github.com apre l'editor completo nel browser, con più file insieme.
- Con un account GitHub si può lavorare su un ramo e aprire una *pull request*: le modifiche si vedono prima di
  pubblicarle e gli altri possono commentarle.
- Per mettere in pausa un progetto senza cancellarlo: `nascosto: true` nel suo file.
