---
# ─── Nottola ────────────────────────────────────────────────────────────────
ordine: 2
nome: Nottola
colore: "#a78bfa"
logo: img/nottola.svg
sfondo_logo: "#1b1640"          # sfondo dietro al logo (facoltativo)
stato: sperimentale
motto: "Astrofotografia con gli smart telescope: misurata, confrontata, raccontata."
tag: [Seestar S50, N.I.N.A., Siril, GraXpert, Python, INDI, Raspberry Pi]
a_cura_di: Dino
link:
  - testo: Apri Nottola ↗
    url: https://dinobaldi.github.io/nottola/
    principale: true
  - testo: GitHub
    url: https://github.com/dinobaldi/nottola
  - testo: Controllare il Seestar S50 con N.I.N.A.
    url: https://dinobaldi.github.io/nottola/seestar-nina/#it
vetrina:
  immagine: https://dinobaldi.github.io/nottola/confronto/img/IC1805_aw.jpg
  testo_alternativo: Nebulosa Cuore IC 1805 ripresa con il Seestar S50
  didascalia: IC 1805, la nebulosa Cuore, elaborata da AstroWizard
pagine:                         # le pagine del progetto, mostrate come tessere
  - titolo: "Nelle foto c'è di più"
    url: https://dinobaldi.github.io/nottola/dipiu/#it
    immagine: img/articolo-dipiu.jpg
    testo: >-
      Satelliti, stadi di razzo e asteroidi passati per caso davanti al telescopio: 67 strisce riconosciute in
      14.828 pose, con la storia di chi le ha lasciate.
    vai: leggi →
  - titolo: "Tre pezzi da stampare per il Seestar S50"
    url: https://dinobaldi.github.io/nottola/stampe3d/#it
    immagine: img/articolo-stampe3d.jpg
    testo: >-
      Un paraluce per filtri da 2 pollici che si sfila da solo, un mirino con attacchi e un leggio polare generato
      alla tua latitudine. File gratuiti, prima versione non ancora stampata.
    vai: leggi →
  - titolo: "PacMan: dare tempo al tempo"
    url: https://dinobaldi.github.io/nottola/pacman/#it
    immagine: img/articolo-pacman.jpg
    testo: >-
      Quattro notti in un anno, 1.676 pose e 9 ore e 19 minuti di luce su NGC 281. Cosa si guadagna continuando ad
      accumulare, misurato: e perché per raddoppiare la qualità serve il quadruplo del tempo.
    vai: leggi →
  - titolo: StackingWizard e AstroWizard vs Siril
    url: https://dinobaldi.github.io/nottola/confronto/
    immagine: https://dinobaldi.github.io/nottola/confronto/img/IC434_si.jpg
    testo: >-
      Stessi file, due elaborazioni automatiche, coppie allineate sulle stelle. Con il tempo d'integrazione
      di ogni stack e i tempi consigliati per un cielo Bortle 7.
    vai: confronto →
  - titolo: "M 33: altazimutale o polare?"
    url: https://dinobaldi.github.io/nottola/confronto/m33/#it
    immagine: https://dinobaldi.github.io/nottola/confronto/m33/img/completo_si.jpg
    testo: >-
      La Galassia del Triangolo ripresa in due serate: Seestar in altazimutale e inclinato in polare su una testa
      fotografica. Qualità delle serate, stack a parità di sub e la somma di tutto.
    vai: approfondimento →
  - titolo: Nottola all-sky
    url: https://dinobaldi.github.io/nottola-allsky/
    immagine: https://dinobaldi.github.io/nottola-allsky/ultima.jpg
    testo: >-
      Il cielo sopra la terrazza, sempre acceso: Raspberry Pi 4 con camera HQ e obiettivo fisheye, nuova immagine
      ogni 10 minuti e timelapse di ogni notte e ogni giorno.
    vai: cielo dal vivo →
  - titolo: Controllare il Seestar S50 con N.I.N.A.
    url: https://dinobaldi.github.io/nottola/seestar-nina/#it
    immagine: img/nottola-nina.jpg
    testo: >-
      Guida completa per comandare il Seestar da N.I.N.A. su un vecchio portatile Windows, in remoto:
      configurazione, script e trappole da evitare. E il confronto con l'app su IC 434 e M 31.
    vai: approfondimento →
  - titolo: Telescopio al lavoro, in diretta
    url: https://dinobaldi.github.io/nottola-allsky/
    immagine: img/nottola-live.jpg
    testo: >-
      Mentre il Seestar accumula fotoni, in cima alla pagina all-sky compare lo stack della notte, aggiornato ogni
      5 minuti con pose sommate, tempo raccolto e dati della ripresa. Di giorno la sezione sparisce.
    vai: stack dal vivo →
  - titolo: Le osservazioni, oggetto per oggetto
    url: https://dinobaldi.github.io/nottola/#it-osservazioni
    immagine: img/nottola-m31.jpg
    testo: >-
      Ogni notte di N.I.N.A. finisce sotto il suo oggetto, nella sezione «Osservazioni». La prima, il 12/12/2026,
      su M 31 e IC 434: tutta la notte su un solo bersaglio, tante pose da sommare.
    vai: osservazioni →
nota: >-
  La camera all-sky si ispira a [indi-allsky](https://github.com/aaronwmorris/indi-allsky)
  di Aaron Morris, il software libero che la fa funzionare. Il Seestar in remoto usa
  [N.I.N.A.](https://nighttime-imaging.eu/) con i plugin Advanced API e Livestack e il solutore
  [ASTAP](https://www.hnsky.org/astap.htm).
---
Gli smart telescope hanno reso l'astrofotografia alla portata di tutti, ma cosa si ottiene davvero da un cielo
di periferia? Nottola parte dai dati: ogni notte di riprese con un Seestar S50 viene elaborata in automatico con
due catene diverse, StackingWizard + AstroWizard da una parte e Siril con GraXpert e calibrazione del colore sul
catalogo Gaia dall'altra. Le coppie sono allineate sulle stelle e confrontate oggetto per oggetto, senza ritocchi.

Dalle stesse riprese si misura il cielo (Bortle 7, 18,5 mag/arcsec² senza Luna) e si ricavano i tempi di
posa giusti per questo cielo. Gli approfondimenti mettono alla prova una scelta alla volta, come la montatura;
una camera all-sky sorveglia il cielo giorno e notte. Da dicembre 2026 il Seestar lavora anche da solo tutta la
notte, comandato in remoto da N.I.N.A., con lo stack pubblicato in diretta. L'obiettivo: un progetto open source e didattico per chi
comincia, dai ragazzi agli appassionati.
