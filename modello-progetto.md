---
# ─── MODELLO: copia questo file in _progetti/ con un nome nuovo (es. _progetti/mio-progetto.md) ───
# Le righe che iniziano con # sono commenti: si possono lasciare o togliere.
ordine: 3                       # posizione nella pagina: 1 = primo, 2 = secondo…
nome: Nome del progetto
colore: "#fbbf24"               # colore della scheda (codice esadecimale, es. da https://htmlcolorcodes.com)
logo: img/mio-logo.svg          # immagine quadrata caricata nella cartella img/ (facoltativa)
# sfondo_logo: "#ffffff"        # colore dietro al logo (facoltativo)
stato: in sviluppo              # es. «idea», «prototipo», «v1.0»
motto: Una frase che dice cosa fa il progetto.
punti:                          # 2-4 punti forti (facoltativi)
  - primo punto
  - secondo punto
tag: [Python, Arduino, Blender] # tecnologie usate
a_cura_di: Luca
link:                           # pulsanti in fondo alla scheda
  - testo: GitHub ↗
    url: https://github.com/utente/progetto
    principale: true            # il pulsante colorato (uno solo)
  - testo: Demo
    url: https://esempio.it
# approfondisci:                # riquadro in evidenza in fondo alla scheda, e scorciatoia in cima alla pagina
#   titolo: Vuoi saperne di più?
#   testo: Una frase su cosa si trova sul sito del progetto.
#   testo_link: Vai sul sito
#   url: https://…
vetrina:                        # immagine grande a destra (facoltativa)
  immagine: img/mio-progetto.jpg
  testo_alternativo: Cosa si vede nell'immagine
  didascalia: Una riga sotto l'immagine
  # video: https://…/video.mp4    # facoltativo: al posto dell'immagine un video (mp4), l'immagine fa da copertina
# sezioni:                      # in alternativa alle tessere: una riga per sezione, con una frase e i link (numeri 1, 1.1… automatici, seguono l'ordine)
#   - titolo: Riprendere
#     url: https://…/#sezione        # facoltativo: rende cliccabile il titolo della sezione
#     (nei link, numero: false toglie il numero a un link che non è un articolo)
#     sottotitolo: dal telescopio alle pose
#     testo: Una frase che spiega cosa c'è in questa sezione.
#     link:
#       - testo: Prima pagina
#         url: https://…
#       - testo: Seconda pagina
#         url: https://…
# pagine:                       # tessere con le pagine del progetto (facoltative)
#   - titolo: Prima pagina
#     url: https://…
#     immagine: img/pagina1.jpg
#     testo: Due righe che spiegano la pagina.
#     vai: apri →
# nota: Una riga finale, anche con [link](https://…).
# nascosto: true                # mette in pausa la scheda senza cancellarla
---
Qui va l'**abstract**: due paragrafi che spiegano il progetto a chi non lo conosce.
Che problema risolve, come funziona, cosa si è imparato facendolo.

Si scrive in testo normale. Una riga vuota separa i paragrafi; **grassetto**, *corsivo* e
[link](https://id-lab.tech) si fanno così.
