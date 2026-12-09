# PHENOMA DIAG

[Italiano](#italiano) · [English](#english)

---

## Italiano

**PHENOMA DIAG** è una EPROM diagnostica «a gradini», una per ogni scheda: si monta al posto della EPROM del gioco, prova la scheda un gradino alla volta e dice che cosa ha trovato; il manuale dice, per ogni codice, quali chip guardare. Per ogni scheda ci sono la ROM pronta da masterizzare, il manuale d’uso in italiano e in inglese e i risultati delle prove. Oggi c’è una scheda sola: la Cinematronics di Dragon’s Lair e Space Ace (72-12035-01, cartella `dl-sa/`), dove la ROM fa nove gradini, dallo 0 all’8, e scrive sul tabellone che cosa ha trovato.

> **dl-sa · stato all’8 dicembre 2026.** La v1f è provata sul modello (il nostro modello al computer della scheda), in LGL, l’emulatore, e su schede vere, solo con la Merlin (la scheda di Shaun D. Wood che sostituisce la scheda ROM; manuale, pag. 42): mai con un lettore vero, né con le immagini per la scheda ROM originale e per l’Arthur (la scheda principale di Wood; manuale, pag. 47). La v1f è girata su schede vere solo dall’8 dicembre (la v1e dal 29 novembre: manuale, pag. 2 e 42). Quello che c’è scritto nel manuale dice che cosa dovresti vedere secondo il modello e secondo LGL; ogni prova dice dove è stata fatta, e la prova vera è la tua.

### Le schede

Il progetto è organizzato per scheda, non per gioco: una cartella per ogni scheda, una riga nella tabella.

| Cartella | Scheda | Giochi | Versione attuale | Stato |
|---|---|---|---|---|
| [`dl-sa/`](dl-sa/) | Cinematronics 72-12035-01 | Dragon’s Lair / Space Ace | v1f | provata al computer e su schede vere, solo con la Merlin (la v1e dal 29 novembre); mai con un lettore vero |

Nella cartella di una scheda: la ROM (le immagini per i vari chip, con md5 e somme), il manuale in italiano e in inglese, la storia delle versioni.

### Autori

Alan D'Angelo & Claude AI · phenoma.org. Opera amatoriale e non commerciale.

### Licenza

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International); il testo legale completo è nel file [LICENSE](LICENSE). In breve: puoi copiare, ridistribuire e adattare il materiale di questo progetto, ma solo per scopi non commerciali, citando gli autori e la licenza (con il link), indicando se hai fatto modifiche e distribuendo le tue modifiche con la stessa licenza. Vale il testo di LICENSE, non questo riassunto.

### I nostri debiti

Quello che dobbiamo ad altri, voce per voce. Nessun loro codice è stato copiato: ogni istruzione di PHENOMA DIAG è scritta da zero.

- **ad Alessandro Bolgia**, per l’idea e per i test: la richiesta, le prove su schede vere, le foto e le riparazioni, le risposte e le domande che hanno cambiato la ROM, e Hermes, il suo hexter/sony/sony.py, che abbiamo studiato per il protocollo seriale dei lettori Pioneer;
- **a Shaun D. Wood**, per il suo lavoro: la DLdiag del 2018, la Merlin-8000 e l’Arthur, le sue schede su cui la ROM gira (la Merlin ha già girato su schede vere, con la v1e e con la v1f; l’immagine per l’Arthur non ancora, e non è in questo progetto), il suo firmware che abbiamo studiato, le istruzioni di installazione e le carte degli interruttori del suo sito.

L’elenco completo, voce per voce, è in [dl-sa/README.md](dl-sa/README.md#i-nostri-debiti) e a pag. 50-51 del manuale di dl-sa.

### Segnalare quello che vedi

Se provi la ROM su una scheda, quello che vedi serve, soprattutto se è diverso da quanto scritto nel manuale: «Quello che hai visto di diverso da quanto scritto nelle schede, scrivilo nelle note: è proprio quello che serve per la prossima bozza» (manuale di dl-sa, pag. 48-49). Il manuale ha un foglio apposta, il foglio di riparazione (pag. 48-49: scheda, revisione, numero di serie, data, somma riletta col programmatore; poi, passo per passo, che cosa hai visto, il codice, la misura, le note), e otto domande brevi (pag. 52, «Domande aperte»). Puoi riportare le stesse cose in una **issue** di questo progetto GitHub: quale file hai usato, la somma riletta, la scheda e quello che vedi. Lo facciamo nel tempo libero: rispondiamo quando possiamo.

### Nessuna garanzia

Tutto è offerto «così com’è», senza alcuna garanzia (licenza, sezione 5). Prima di accendere guarda lo stato delle prove della tua scheda (qui sopra e nella sua cartella) e leggi, nel suo manuale, «Prima di cominciare» (per dl-sa: pag. 2-3, cabinato spento, contagettoni e lettore staccati, prima su una scheda buona).

---

## English

**PHENOMA DIAG** is a “staged” diagnostic EPROM, one for each board: it is installed in place of the game EPROM, tests the board one stage at a time and tells you what it found; for each code, the manual says which chips to look at. For each board you will find the ROM ready to program (burn), the user manual in Italian and English, and the test results. Today there is only one board: the Cinematronics Dragon’s Lair and Space Ace board (72-12035-01, folder `dl-sa/`), where the ROM runs nine stages, 0 to 8, and shows what it found on the scoreboard.

> **dl-sa · status as of December 8, 2026.** The v1f is tested on the model (our computer model of the board), in LGL, the emulator, and on real boards, only with the Merlin (Shaun D. Wood’s board that replaces the ROM board; manual, p. 42): never with a real player or with the images for the original ROM board and the Arthur (Wood’s main board; manual, p. 47). The v1f has run on real boards only since Dec 8 (the v1e since Nov 29: manual, pp. 2 and 42). What is written in the manual tells you what you should see according to the model and according to LGL; every test says where it was done, and the real test is yours.

### The boards

The project is organized by board, not by game: one folder per board, one row in the table.

| Folder | Board | Games | Current version | Status |
|---|---|---|---|---|
| [`dl-sa/`](dl-sa/) | Cinematronics 72-12035-01 | Dragon’s Lair / Space Ace | v1f | tested on the computer and on real boards, only with the Merlin (the v1e since Nov 29); never with a real player |

In a board’s folder: the ROM (the images for the various chips, with md5 and checksums), the manual in Italian and English, the version history.

### Authors

Alan D'Angelo & Claude AI · phenoma.org. Amateur, non-commercial work.

### License

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International); the full legal text is in the file [LICENSE](LICENSE). In short: you may copy, redistribute and adapt the material of this project, but only for non-commercial purposes, giving credit to the authors, naming the license (with its link), indicating if you made changes, and distributing your changes under the same license. Only the LICENSE text is binding, not this summary.

### What we owe

What we owe to others, item by item. None of their code was copied: every instruction of PHENOMA DIAG is written from scratch.

- **to Alessandro Bolgia**, for the idea and for the tests: the request, the tests on real boards, the photos and the repairs, the answers and the questions that changed the ROM, and Hermes, his hexter/sony/sony.py, which we studied for the serial protocol of the Pioneer players;
- **to Shaun D. Wood**, for his work: the DLdiag of 2018, the Merlin-8000 and the Arthur, his boards that the ROM runs on (the Merlin has already run on real boards, with the v1e and the v1f; the image for the Arthur has not yet, and it is not in this project), his firmware, which we studied, the installation instructions and the switch charts from his website.

The complete list, item by item, is in [dl-sa/README.md](dl-sa/README.md#what-we-owe) and on pp. 50-51 of the dl-sa manual.

### Reporting what you see

If you try the ROM on a board, what you see helps us, especially if it differs from what the manual says: “Whatever you saw that differs from what is written on the sheets, write it in the notes: that is exactly what is needed for the next draft” (dl-sa manual, pp. 48-49). The manual has a worksheet for this, the repair worksheet (pp. 48-49: board, revision, serial number, date, checksum read back with the programmer; then, step by step, what you saw, the code, the measurement, the notes), and eight short questions (p. 52, “Open questions”). You can report the same things by opening an **issue** in this GitHub project: which file you used, the checksum you read back, the board and what you see. We do this in our spare time: we reply when we can.

### No warranty

Everything is offered “as is”, with no warranty (license, section 5). Before powering on, check the test status of your board (above and in its folder) and read “Before you start” in its manual (for dl-sa: pp. 2-3, cabinet powered off, coin counter and laserdisc player disconnected, first on a good board).
