---
# ─── Labellula ──────────────────────────────────────────────────────────────
ordine: 1                       # posizione nella pagina (1 = primo)
nome: Labellula
colore: "#5eead4"               # colore della scheda
logo: img/labellula.svg
stato: v0.4 · disponibile
motto: Il tuo archivio fotografico, finalmente ritrovabile.
punti:
  - "schede leggibili accanto alle foto: restano tue anche senza Labellula"
  - ricerca per parole e per significato, interfaccia in 5 lingue
  - gira con Ollama su una GPU di casa, o sul processore per la parte di base
  - "novità 0.4: albero genealogico e volti riconosciuti, solo in locale e anche senza scheda video"
tag: [Python, Ollama, Qwen-VL, SigLIP, SQLite FTS5, AGPL-3.0]
a_cura_di: Dino
link:
  - testo: labellula.it ↗
    url: https://labellula.it/
    principale: true
  - testo: GitHub ↗
    url: https://github.com/dinobaldi/labellula
  - testo: Versioni
    url: https://github.com/dinobaldi/labellula/releases
  - testo: Guida
    url: https://github.com/dinobaldi/labellula/blob/main/docs/GUIDA.md
approfondisci:                  # riquadro in evidenza in fondo alla scheda (facoltativo)
  titolo: Vuoi saperne di più?
  testo: >-
    Su labellula.it trovi come funziona, dalla foto alla scheda, cosa può fare per famiglie e musei, gli articoli
    e il programma da scaricare gratis.
  testo_link: Vai su labellula.it
  url: https://labellula.it/
vetrina:
  immagine: img/labellula-app.jpg
  testo_alternativo: "Schermata di Labellula: griglia di foto di computer d'epoca e scheda di una foto"
  didascalia: La ricerca sull'archivio dimostrativo di ctrlalt.museum
---
Decine di migliaia di foto digitali, anni di cartelle con nomi improvvisati e nessuna descrizione: ritrovare
un'immagine diventa impossibile. Labellula fa «guardare» ogni foto a un modello di intelligenza artificiale
che gira sul proprio computer e scrive accanto all'immagine una scheda in testo semplice: titolo, descrizione,
testi visibili, categoria, parole chiave. Luogo e periodo arrivano da GPS, EXIF e nomi delle cartelle,
sempre con la fonte di ogni dato.

Quello che si può ricavare senza scheda video lo calcola il processore: date, luoghi, numero di persone,
qualità e i soggetti riconosciuti (razze di cani, fiori, auto, computer d'epoca). Le schede si cercano per
parole e per significato, si esportano in CSV e diventano bozze di schede ICCD per musei e archivi.
Nessuna foto lascia il computer.

Con la versione 0.4 entra la famiglia: un albero genealogico costruito con domande guidate, i volti riconosciuti
e dati un nome una volta sola, e ogni scheda dice chi compare, con la parentela e l'età alla data della foto.
Tutto resta sul computer e funziona anche senza scheda video. Si aggiungono il filtro «Strumento» (telefono,
fotocamera, drone, telescopio…), l'ordine dei risultati e una cartella di appoggio per scegliere le foto del
libro di famiglia.

È nata per catalogare l'archivio di [ctrlalt.museum](https://ctrlalt.museum/),
il museo dei computer di Pavia.
