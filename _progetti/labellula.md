---
# ─── Labellula ──────────────────────────────────────────────────────────────
ordine: 1                       # posizione nella pagina (1 = primo)
nome: Labellula
colore: "#5eead4"               # colore della scheda
logo: img/labellula.svg
stato: v0.3 · 0.4 in sviluppo
motto: Il tuo archivio fotografico, finalmente ritrovabile.
punti:
  - "schede leggibili accanto alle foto: restano tue anche senza Labellula"
  - ricerca per parole e per significato, interfaccia in 5 lingue
  - gira con Ollama su una GPU di casa, o sul processore per la parte di base
tag: [Python, Ollama, Qwen-VL, SigLIP, SQLite FTS5, AGPL-3.0]
a_cura_di: Dino
link:
  - testo: GitHub ↗
    url: https://github.com/dinobaldi/labellula
    principale: true
  - testo: Versioni
    url: https://github.com/dinobaldi/labellula/releases
  - testo: Guida
    url: https://github.com/dinobaldi/labellula/blob/main/docs/GUIDA.md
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
Nessuna foto lascia il computer. È nata per catalogare l'archivio di [ctrlalt.museum](https://ctrlalt.museum/),
il museo dei computer di Pavia.
