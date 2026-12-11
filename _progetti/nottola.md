---
# ─── Nottola ────────────────────────────────────────────────────────────────
ordine: 2
nome: Nottola
colore: "#a78bfa"
logo: img/nottola.svg
sfondo_logo: "#1b1640"          # sfondo dietro al logo (facoltativo)
stato: sperimentale
motto: "Astrofotografia con gli smart telescope: misurata, confrontata, raccontata."
tag: [Seestar S50, Siril, GraXpert, Python, INDI, Raspberry Pi]
a_cura_di: Dino
link:
  - testo: Apri Nottola ↗
    url: https://dinobaldi.github.io/nottola/
    principale: true
  - testo: GitHub
    url: https://github.com/dinobaldi/nottola
vetrina:
  immagine: https://dinobaldi.github.io/nottola/img/IC1805_aw.jpg
  testo_alternativo: Nebulosa Cuore IC 1805 ripresa con il Seestar S50
  didascalia: IC 1805, la nebulosa Cuore, elaborata da AstroWizard
pagine:                         # le pagine del progetto, mostrate come tessere
  - titolo: AstroWizard contro Siril
    url: https://dinobaldi.github.io/nottola/
    immagine: https://dinobaldi.github.io/nottola/img/NGC281_si.jpg
    testo: >-
      Stessi file, due elaborazioni automatiche, coppie allineate sulle stelle. Con il tempo d'integrazione
      di ogni stack e i tempi consigliati per un cielo Bortle 7.
    vai: confronto →
  - titolo: "M 33: altazimutale o polare?"
    url: https://dinobaldi.github.io/nottola/m33/#it
    immagine: https://dinobaldi.github.io/nottola/m33/img/completo_si.jpg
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
nota: >-
  La camera all-sky si ispira a [indi-allsky](https://github.com/aaronwmorris/indi-allsky)
  di Aaron Morris, il software libero che la fa funzionare.
---
Gli smart telescope hanno reso l'astrofotografia alla portata di tutti, ma cosa si ottiene davvero da un cielo
di periferia? Nottola parte dai dati: ogni notte di riprese con un Seestar S50 viene elaborata in automatico con
due catene diverse, StackingWizard + AstroWizard da una parte e Siril con GraXpert e calibrazione del colore sul
catalogo Gaia dall'altra. Le coppie sono allineate sulle stelle e confrontate oggetto per oggetto, senza ritocchi.

Dalle stesse riprese si misura il cielo (Bortle 7, 18,5 mag/arcsec² senza Luna) e si ricavano i tempi di
posa giusti per questo cielo. Gli approfondimenti mettono alla prova una scelta alla volta, come la montatura;
una camera all-sky sorveglia il cielo giorno e notte. L'obiettivo: un progetto open source e didattico per chi
comincia, dai ragazzi agli appassionati.
