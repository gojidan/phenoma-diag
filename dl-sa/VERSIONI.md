# Storia delle versioni · Version history

[Italiano](#italiano) · [English](#english) · [← dl-sa](README.md)

---

## Italiano

Scheda Cinematronics 72-12035-01 (Dragon’s Lair / Space Ace). Questa pagina dice solo quello che dicono il manuale e le note uscite con ogni versione (che non sono in questo progetto): dove i dettagli di una versione mancano, non aggiungiamo altro. I rimandi di pagina sono quelli del manuale.

| Versione | Data | In breve |
|---|---|---|
| **v1f** | 7 dicembre 2026 | Quella di questa cartella. Cambia una cosa sola nella EPROM: la prova interna di J1 (E74). Provata sul modello, in LGL e su schede vere (dall’8 dicembre), solo con la Merlin. |
| **v1e** | 24 novembre 2026 | La prima versione da provare, con il manuale bozza 4 (in italiano). Dal 29 novembre è girata su schede vere. |
| prima della v1e | | Non descritta nelle note delle versioni né nel manuale, che cita solo la v1c (pag. 3). |

### v1f · 7 dicembre 2026

- **Da dove nasce.** Dalla foto dell’E74 della terza scheda (6 dicembre, con la v1e: pag. 42): quella foto ha portato alla v1f (pag. 50 e 35).
- **Che cosa cambia nella EPROM.** Una cosa sola: la prova interna di J1 (E74). Dalla v1f prova sempre tutti e due i byte, AA e 55, anche se AA non è tornato (la v1e si fermava al primo che non tornava; pag. 34). Sul tabellone il tipo 1 mostra «letto con AA, letto con 55» e il tipo 2 ha X = 252, non più 125; il tipo 3 è uguale (pag. 35). Tutto il resto della EPROM fa quello che faceva la v1e.
- **Somme e firma.** Le somme sul chip sono cambiate (pag. 3): immagine principale 2764 1100 (era 1F00), 27128 2200 (era 3E00), 27256 4400 (era 7C00); Merlin 27C040 F800 (era F000). La stringa a 1D90 dice «v1f GRADINI 0-8 06DIC2026» (la data nella stringa è il 6 dicembre; la v1f è uscita il 7). Una somma uguale non basta: 1100 era anche l’immagine principale v1c, e 1F00 è sia la Merlin v1f a 8 KB sia l’immagine principale v1e a 8 KB: guarda la stringa a 1D90.
- **Immagini.** Le quattro di [`rom/`](rom/); md5, crc32 e somme in [`rom/SOMME.txt`](rom/SOMME.txt).
- **Manuale.** Uscita con il manuale rifatto per intero (bozza 5, 52 pagine, che prende il posto della bozza 4), con quello che si è imparato dalle schede vere: la sonda logica a J2 e J1, i LED con la Merlin, il 300 letto sul bus a vuoto (l’AY: pag. 42), i casi veri (pag. 42) e una pagina nuova per le schede che non partono (pag. 45). L’8 dicembre 2026 sono uscite insieme la bozza 6 (italiano) e la draft 6 (inglese), con le stesse 52 pagine: sostituiscono la bozza 5 italiana e la draft 5 inglese del 7 dicembre. La bozza 7 (italiano) e la draft 7 (inglese) hanno la stessa data, l’8 dicembre 2026, e ancora 52 pagine: sostituiscono la bozza 6 e la draft 6, e dicono che la v1f è girata su schede vere dall’8 dicembre, solo con la Merlin (pag. 1, 2 e 42). La ROM non cambia: è sempre la v1f.
- **Stato.** Provata sul modello, in LGL, l’emulatore (le stesse corse della v1e), e su schede vere, solo con la Merlin (dall’8 dicembre): mai con un lettore vero, né con le immagini per la scheda ROM originale e per l’Arthur (pag. 1, 2, 42, 46, 47 e 50).

### v1e · 24 novembre 2026

- **Uscita.** Uscita come «la prima versione da provare» di PHENOMA DIAG, la EPROM diagnostica a gradini per la scheda Cinematronics di Dragon’s Lair e Space Ace, con il suo manuale (bozza 4, 47 pagine, che prende il posto della bozza 3).
- **Immagini.** Quattro, una per ciascun tipo di chip della v1f (Merlin 27C040, 2764, 27128, 27256); le loro somme sul chip sono i valori «era» della voce v1f qui sopra (pag. 3). I file della v1e non sono in questo progetto.
- **Stato.** Quando è uscita non era mai girata su una scheda vera: provata solo su un modello della scheda al computer e nell’emulatore. Dal 29 novembre 2026 la v1e è girata su schede vere, sempre con la Merlin: almeno quattro schede (29 novembre, 6 e 7 dicembre; pag. 42 e 50). Con la v1e è stato trovato e riparato il primo guasto vero (E61, 6 dicembre; pag. 42).

### Prima della v1e

Le note delle versioni e il manuale non descrivono le versioni che hanno preceduto la v1e; il manuale ne cita solo una, la v1c, per dire che la sua immagine principale aveva la stessa somma (1100) della v1f (pag. 3).

---

## English

Cinematronics 72-12035-01 board (Dragon’s Lair / Space Ace). This page says only what the manual and the notes released with each version (which are not in this project) say: where the details of a version are missing, we add nothing. The page references are those of the manual.

| Version | Date | In short |
|---|---|---|
| **v1f** | December 7, 2026 | The one in this folder. It changes one thing only in the EPROM: the internal test of J1 (E74). Tested on the model, in LGL and on real boards (since Dec 8), only with the Merlin. |
| **v1e** | November 24, 2026 | The first version to be tested, with the Italian manual, draft 4. Since Nov 29 it has run on real boards. |
| before the v1e | | Not described in the version notes or in the manual, which mentions only the v1c (p. 3). |

### v1f · December 7, 2026

- **Where it comes from.** From the photo of the E74 of the third board (Dec 6, with the v1e: p. 42): that photo led to the v1f (pp. 50 and 35).
- **What changes in the EPROM.** One thing only: the internal test of J1 (E74). Since the v1f it always tests both bytes, AA and 55, even if AA did not match (the v1e stopped at the first one that did not match; p. 34). On the scoreboard, type 1 shows “read with AA, read with 55” and type 2 has X = 252, no longer 125; type 3 is the same (p. 35). Everything else in the EPROM does what the v1e did.
- **Checksums and signature.** The chip checksums changed (p. 3): main image 2764 1100 (was 1F00), 27128 2200 (was 3E00), 27256 4400 (was 7C00); Merlin 27C040 F800 (was F000). The string at 1D90 says “v1f GRADINI 0-8 06DIC2026” (the date in the string is December 6; the v1f was released on December 7). A matching checksum is not enough: 1100 was also the main image v1c, and 1F00 is both the Merlin v1f at 8 KB and the main image v1e at 8 KB: look at the string at 1D90.
- **Images.** The four in [`rom/`](rom/); md5, crc32 and checksums in [`rom/SOMME.txt`](rom/SOMME.txt).
- **Manual.** Released with the manual rewritten in full (the Italian draft 5, 52 pages, which takes the place of draft 4), with what was learned from the real boards: the logic probe on J2 and J1, the LEDs with the Merlin, the 300 read from the empty bus (the AY: p. 42), the real cases (p. 42) and a new page for the boards that do not start (p. 45). On December 8, 2026 the Italian draft 6 and the English draft 6 came out together, with the same 52 pages: they replace the Italian draft 5 and the English draft 5 of December 7. The Italian draft 7 and the English draft 7 have the same date, December 8, 2026, and again 52 pages: they replace the Italian draft 6 and the English draft 6, and they say that the v1f has run on real boards since December 8, only with the Merlin (pp. 1, 2 and 42). The ROM does not change: it is still the v1f.
- **Status.** Tested on the model, in LGL, the emulator (the same runs as the v1e), and on real boards, only with the Merlin (since Dec 8): never with a real player or with the images for the original ROM board and the Arthur (pp. 1, 2, 42, 46, 47 and 50).

### v1e · November 24, 2026

- **Release.** Released as the first version of PHENOMA DIAG to be tested, the staged diagnostic EPROM for the Cinematronics Dragon’s Lair and Space Ace board, with its manual (the Italian draft 4, 47 pages, which takes the place of draft 3).
- **Images.** Four, one for each chip type of the v1f (Merlin 27C040, 2764, 27128, 27256); their chip checksums are the “was” values in the v1f entry above (p. 3). The v1e files are not in this project.
- **Status.** When it was released it had never run on a real board: tested only on a computer model of the board and in the emulator. Since November 29, 2026 the v1e has run on real boards, always with the Merlin: at least four boards (Nov 29, Dec 6 and 7; pp. 42 and 50). With the v1e the first real fault was found and repaired (E61, Dec 6; p. 42).

### Before the v1e

The version notes and the manual do not describe the versions that came before the v1e; the manual mentions only one, the v1c, to say that its main image had the same checksum (1100) as the v1f (p. 3).
