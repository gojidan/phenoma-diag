# PHENOMA DIAG · dl-sa · Cinematronics 72-12035-01 (Dragon’s Lair / Space Ace)

[Italiano](#italiano) · [English](#english) · [← PHENOMA DIAG](../README.md)

---

## Italiano

La EPROM diagnostica per la scheda Cinematronics di Dragon’s Lair e Space Ace (72-12035-01), versione **v1f**: tutti i gradini, dallo 0 all’8. Nella EPROM la firma «PHENOMA DIAG v1» sta all’indirizzo 1D80 e, subito dopo, a 1D90, c’è la stringa «v1f GRADINI 0-8 06DIC2026».

> **Stato all’8 dicembre 2026.** La v1f è provata sul modello (il nostro modello al computer della scheda), in LGL, l’emulatore, e su schede vere, solo con la Merlin (pag. 42 del manuale): mai con un lettore vero, né con le immagini per la scheda ROM originale e per l’Arthur (pag. 47). La v1f è girata su schede vere solo dall’8 dicembre (la v1e dal 29 novembre: pag. 2 e 42). I rimandi di pagina di questo file sono quelli del manuale.

### In questa cartella

| Percorso | Contenuto |
|---|---|
| [`rom/`](rom/) | le quattro immagini della v1f e [`SOMME.txt`](rom/SOMME.txt) (md5, crc32 e somme) |
| [`manuale/`](manuale/) | il manuale d’uso, bozza 7 (8 dicembre 2026), in italiano e in inglese |
| [`VERSIONI.md`](VERSIONI.md) | la storia delle versioni |

### Come si usa, in breve

Dalla copertina del manuale (pag. 1):

1. Leggi «Prima di cominciare» (pag. 2-3): cabinato spento, contagettoni e lettore staccati, prima su una scheda buona.
2. Scegli il file per la tua scheda (pag. 4), masterizzalo e rileggi la EPROM col programmatore.
3. Accendi e segui l’albero d’ingresso (pag. 5): ogni risposta ti manda a una pagina. Ogni passo ha la sua pagina; quello che vedi lo scrivi sul foglio (pag. 48).

Gli strumenti (il programmatore di EPROM, un tester con la funzione Hz e gli altri della lista): pag. 3.

### Quale file per quale scheda

Come dice il manuale a pag. 3-4. I file sono in [`rom/`](rom/).

| Scheda e chip | File | Nota del manuale |
|---|---|---|
| Scheda ROM originale di serie (Dragon’s Lair, Space Ace): una 2764 (8 KB) in U1 | `PHENOMA_DIAG_v1f_cinematronics_8K.bin` | La EPROM va in U1 (il primo zoccolo: risponde agli indirizzi 0000-1FFF), al posto della EPROM del gioco. Le altre quattro (U2-U5) restano dove sono: le guarda il gradino 8. |
| Scheda di serie o combinata, con una 27128 (16 KB) | `PHENOMA_DIAG_v1f_cinematronics_16K.bin` | La stessa immagine da 8 KB scritta due volte (dedotto dalla piedinatura, non provato; sulla combinata la levetta può stare dove vuole). |
| Scheda di serie con una 27256 (32 KB) | `PHENOMA_DIAG_v1f_cinematronics_32K.bin` | La stessa immagine da 8 KB scritta quattro volte (dedotto dalla piedinatura, non provato). |
| Merlin (la scheda di Wood, la stessa per le versioni 1000, 8000 e Dx; sostituisce la scheda ROM): una 27C040 o 27C4001 (512 KB) | `PHENOMA_DIAG_v1f_merlin_512K.bin` | Otto copie uguali: otto banchi da 64 KB, ognuno con l’immagine da 8 KB e FF per il resto (non si sa quale banco la Merlin presenti all’accensione: con otto copie non importa). La EPROM va sulla Merlin al posto di quella di Wood; finché la nostra è montata non ci sono né il menù né i giochi: per giocare si rimette la EPROM di prima. |

Su una scheda vera è girata, per quanto ne sappiamo, solo l’immagine Merlin (la v1e e la v1f: pag. 42). La tabella di pag. 4 elenca anche un’immagine per l’Arthur, la scheda principale di Wood: «non è l’uso di questo manuale», è un’«immagine per la taratura degli autori, non fornita con questo manuale», e non è in questa cartella. L’immagine da 8 KB della Merlin non è quella del file da 8K: non fa le stesse prove (pag. 4) e la sua somma è 1F00 (sul tabellone, 017400).

### Somme e md5

Prima di masterizzare controlla l’md5; dopo, rileggi il chip e controlla la somma e la firma (pag. 3-4).

| File | Byte | Somma a 16 bit | Somma a 32 bit | md5 |
|---|---|---|---|---|
| `PHENOMA_DIAG_v1f_cinematronics_8K.bin` | 8192 | 1100 | 000C1100 | `b16ef9d810a5d0cc51d805c70ede9e85` |
| `PHENOMA_DIAG_v1f_cinematronics_16K.bin` | 16384 | 2200 | 00182200 | `240ad9f2cf1e01a141837da7f3641120` |
| `PHENOMA_DIAG_v1f_cinematronics_32K.bin` | 32768 | 4400 | 00304400 | `b123757674f1f098660825d49ebdbb05` |
| `PHENOMA_DIAG_v1f_merlin_512K.bin` | 524288 | F800 | 0759F800 | `ca5514370bac6b6c5d1be74053abb3dc` |

La somma che dà il programmatore è quella di tutto il chip, e dipende dal chip. Il tabellone, col codice 29, mostra la somma calcolata dei soli 8 KB che la CPU vede, in ottale (sei cifre): va confrontata con l’attesa, che è sempre la stessa qualunque sia il chip: 010400 per l’immagine principale (= 1100), 017400 per la Merlin (= 1F00). Con una 27128 il programmatore dice 2200, ma l’attesa del tabellone resta 010400: è giusto così.

Le somme sono cambiate con la v1f (pag. 3): immagine principale 2764 1100 (era 1F00), 27128 2200 (era 3E00), 27256 4400 (era 7C00); Merlin 27C040 F800 (era F000). Una somma uguale non basta: 1100 era anche l’immagine principale v1c; 1F00 è sia la Merlin v1f a 8 KB sia l’immagine principale v1e a 8 KB. Guarda la stringa a 1D90.

Anche il crc32 è in [`rom/SOMME.txt`](rom/SOMME.txt); dalla cartella `rom/`, `md5sum -c SOMME.txt` controlla i quattro file (Linux e Git Bash). Su Windows, in PowerShell, `Get-FileHash -Algorithm MD5 <file>`; su macOS, `md5 <file>`: poi confronta con la tabella qui sopra.

### Che cosa prova

Nove gradini, dallo 0 all’8, più il riepilogo (90). Il gradino è un gruppo di prove (0-8). Il passo è il numero a due cifre che leggi ai crediti: la prima cifra è il gradino (11 = gradino 1, passo 1). Dal manuale, pag. 7:

| Gradino | Che cosa prova | Pagine |
|---|---|---|
| 0 · CPU ed EPROM | La prova delle luci; i registri di base e le linee A8-A12; la somma della EPROM per prima (codice 29); poi la CPU, le linee dati e A0-A7. | 12-15 |
| 1 · Attesa e decodifica | J2, le due onde su J2-5 (il quarzo, poi il WAIT) e l’ascolto del lettore: J1 si accende solo se la ROM sa che è libera. | 16-18 |
| 2 · RAM | U3: linee dati, linee d’indirizzo, ogni cella; gli specchi solo sulla Merlin. Se trova un guasto ripete la prova in anello. | 19-22 |
| 3 · Tabellone | Ogni carattere su ogni cifra, 25 secondi: da guardare, la ROM non giudica. | 23 |
| 4 · Comandi | Niente premuto? «Premi START 1 se hai i comandi», poi un comando alla volta (senza risposta in 10 secondi il gradino è saltato: non è un guasto); i pulsanti skill di Space Ace (facoltativi); il contagettoni, solo su richiesta: un solo scatto. | 25-27 |
| 5 · Interrupt | Il periodo misurato e la sua classe: 32,768 · 16,384 · 8,192 · 4,096 ms (tutte e quattro sono una scheda a posto), oppure un guasto. | 28-29 |
| 6 · Suono e dip | I registri dell’AY scritti e riletti (la CPU giudica); quattro suoni da ascoltare; i dip A e B dal vivo. | 30-31 |
| 7 · Lettore | La ROM ascolta e riconosce da sola: J1 libera, LD-V1000 o Dexter, Pioneer seriale. Il moto del disco solo se premi START 1. | 32-37 |
| 8 · Le altre EPROM | La somma di ogni zoccolo U2-U5, la versione riconosciuta (DL o Space Ace). Solo con la scheda ROM originale: non c’è sulla Merlin. | 38-40 |
| 90 · Riepilogo e menù | Una lettera per gradino (P passato, E errore, H da guardare, - non eseguito), poi i guasti uno alla volta; coi comandi, il menù. | 41 |

Che cosa la ROM non sa vedere, e che cosa non è stato provato: pag. 46-47 del manuale.

### Prima di cambiare un chip

- **E73 tipo 1 a lettore staccato**: via la spina dei LED; poi, prima di cambiare U20 o U21, una 4,7 kΩ da J1-16 a +5 V e più accensioni: se l’E73 sparisce, quella parte è sana (togli la resistenza); se no, è la scheda (visto su una sola scheda: pag. 33 e 37).
- **E74 «314 063» su una Rev-A non modificata** (80-12035-01 senza lettera): non è un guasto (visto su una scheda sola: 8 dic, v1f). Su quella scheda ogni altro E74 è un guasto, e non si attacca un LD-V1000, né un Dexter in modo LD-V1000; su una Rev-C o una Rev-A già modificata anche 314 063 è un guasto (pag. 34 e 35).

### Dove è stata provata

La v1f è provata sul modello (il modello della scheda al computer), in LGL, l’emulatore, e su schede vere, solo con la Merlin. Fino al 29 novembre PHENOMA DIAG era stata provata solo al computer; da allora la v1e, e dall’8 dicembre la v1f, sono girate su schede vere, sempre con la Merlin. Ogni riga dice che cosa è letto (sul tabellone, in una foto, in un video), misurato o dedotto. Dal manuale, pag. 42:

| Quando · dove | Che cosa si è visto (letto, salvo dove detto) |
|---|---|
| 29 nov, mattina · una scheda principale di Dragon’s Lair / Space Ace, in un cabinato | La corsa fino al passo 66 (in un video), come pag. 8; classe 032768, 32,770 ms (misurato: pag. 28); i quattro suoni a 439,5 · 879,0 · 1758,0 Hz e il sibilo, misurati dall’audio del video, non con un frequenzimetro (pag. 31) |
| 29 nov, sera · la stessa scheda (stessi dip e interrupt), a banco | La corsa intera fino al 90: 72 con genere 0, 75, riepilogo H-PHH, nessun guasto; i LED con la Merlin (pag. 9); a freddo spesso non parte, e la causa non la sappiamo ancora (pag. 45) |
| 6 dic · seconda scheda | E61 tipo 1, 107 E 052300 1 61, riepilogo H-PEH (il 7 è «H»: nessun errore al gradino 7); cambiato l’AY (U19), il gradino 6 passa |
| 6 dic · terza scheda | E74 tipo 1, 1 E 252314 1 74 (v1e, Merlin) |
| 7-8 dic · quarta scheda (una scheda USA) | E73 tipo 1, 1 E 000000 1 73, a lettore staccato: nulla collegato su J1; con la v1e il 7 dic (Merlin) e con la v1f l’8 dic. X = Y = 000: nessun campione basso sugli strobi. U20 è il 74LS244 originale (riferito). Con una 4,7 kΩ da J1-16 a +5 V: nessun E73 in 4 accensioni di fila (8 dic, riferito). Dedotto: quella parte della scheda è sana e la ROM è troppo severa con J1-16 libera, che sulla scheda principale non ha un pull-up (pag. 37); una sola scheda, non una regola. Se la resistenza non cambia niente: pag. 33 e 37. |
| 8 dic · una scheda non identificata, con la Merlin (da un video) | La corsa fino al 90 con la v1f, senza comandi né lettore: ogni codice e ogni tempo come nel modello (dall’accensione al 90, 108,4 s); riepilogo H-PHH senza guasti; i suoni dei passi 62-65 non si sentono. |

L’E61 del 6 dicembre (seconda scheda) è il primo guasto vero trovato e riparato con PHENOMA DIAG (pag. 42).

Come è stata provata (manuale, pag. 50):

- Sul modello della scheda al computer (la v1f), che simula la scheda 72-12035-01 con guasti finti (linee bloccate, chip morti, corti, scambi, linee che sbagliano a tratti, byte sbagliati), e con lettori finti: LD-V1000 e Pioneer seriale.
- In LGL, l’emulatore (la v1f, il 7 dicembre, e prima la v1e): la v1f in LGL fa le stesse corse della v1e, e la EPROM gira come sul modello, salvo i limiti dell’emulatore (pag. 47). L’E74 in LGL non parte mai (un lettore c’è sempre): al computer lo giudica solo il modello.
- Su schede vere (la v1e e la v1f; almeno quattro schede provate da Alessandro, sempre con la Merlin): 29 novembre, 6, 7 e 8 dicembre 2026, pag. 42. Un lettore vero, con nessuna versione: mai. La v1f, finora, solo con la Merlin: mai con le immagini per la scheda ROM originale e per l’Arthur.

Su schede vere (la v1e e la v1f, Merlin: pag. 42): le corse fino al 90 (29 nov, 8 dic), un E61 riparato, E74 ed E73. Mai, per quanto ne sappiamo: un lettore vero, i comandi, il gradino 8, le immagini principale e Arthur (pag. 47). L’immagine principale è quella per la scheda ROM originale (pag. 4).

### I manuali

| File | Edizione | Pagine |
|---|---|---|
| [`manuale/PHENOMA_DIAG_manuale_bozza7.pdf`](manuale/PHENOMA_DIAG_manuale_bozza7.pdf) | italiano: Manuale d’uso · bozza 7 · 8 dicembre 2026 (il riferimento) | 52 |
| [`manuale/PHENOMA_DIAG_manual_draft7_EN.pdf`](manuale/PHENOMA_DIAG_manual_draft7_EN.pdf) | inglese: User manual · draft 7 · December 8, 2026 | 52 |

Le due edizioni hanno le stesse pagine e gli stessi numeri di pagina. Se non coincidono, fa fede l’italiano. Sono bozze: come segnalare quello che vedi lo dice il [README del progetto](../README.md#segnalare-quello-che-vedi).

### I nostri debiti

Dalla pagina dei crediti del manuale (pag. 50). Quello che dobbiamo ad altri, voce per voce. Nessun loro codice è stato copiato: ogni istruzione di PHENOMA DIAG è scritta da zero.

Ad Alessandro Bolgia, per l’idea e per i test:

- La richiesta e l’idea: una EPROM diagnostica «a gradini», con un segno di vita misurabile col tester prima ancora del tabellone (15 novembre 2026).
- Le prove su schede vere, che il modello non può fare: la corsa intera fino al 90 con la v1e, il 29 novembre, al suo banco, con la Merlin e i LED, e con la v1f, l’8 dicembre, in un video (pag. 42).
- Le foto e le riparazioni: le foto del 6, del 7 e dell’8 dicembre (E61, E74 ed E73) e l’AY cambiato, che ha confermato l’E61: il primo guasto vero trovato e riparato con PHENOMA DIAG.
- Le risposte e le domande che hanno cambiato la ROM: la foto dell’E74 della terza scheda ha portato alla v1f (pag. 35).
- Hermes, il suo hexter/sony/sony.py: il protocollo seriale dei lettori Pioneer che abbiamo studiato (nessun suo byte è stato copiato).

A Shaun D. Wood, per il suo lavoro:

- La DLdiag del 2018 («Dragon’s Lair Diagnostics - Redo»), con la sua tavola dei chip sospetti e la sua carta dei guasti.
- La Merlin-8000 e l’Arthur, le sue schede su cui la ROM gira: la Merlin ha già girato su schede vere, con la v1e e con la v1f (pag. 42); l’immagine per l’Arthur non ancora.
- Il suo firmware, che abbiamo studiato: la porta seriale e il registro di banco (nessun suo byte è stato copiato).
- Le istruzioni di installazione (Merlin Installation, Arthur Installation).
- Le carte degli interruttori del suo sito, una per ogni versione delle sue schede.

### Fonti di studio

Dalla pagina seguente del manuale (pag. 51). Queste fonti sono state studiate per capire che cosa conviene provare, dove si guarda, quali errori evitare. Nessun loro codice è stato copiato: ogni istruzione di PHENOMA DIAG è scritta da zero.

- Il collaudo di fabbrica Cinematronics del 1983 (LAIRTST3 e LAIRTST6, «GoNoGo») e il manuale di Dragon’s Lair del 1983, con la sua tavola dei codici e dei chip sospetti.
- La DLdiag di Shaun D. Wood (2018, «Dragon’s Lair Diagnostics - Redo»), con la sua tavola dei chip sospetti, e il firmware di Wood per la porta seriale e per il registro di banco della Merlin e dell’Arthur.
- Hermes di Alessandro Bolgia (hexter/sony/sony.py): il protocollo seriale dei lettori Pioneer (cavo a tre fili, logica invertita, 8N1, 4800 o 9600 baud, ?P).
- La guida del Pioneer LD-V4400 (Programmer’s Reference Guide, p. 2-12), il manuale di servizio del Pioneer LD-V4300D e la simulazione del Pioneer 4400 di LGL (il lettore finto del modello, nostra): per la velocità seriale e le risposte a ?P. Fatti del protocollo e dati, non byte copiati.
- Il gioco Dragon’s Lair F2 del 1983, per la durata dell’impulso del contagettoni e per la sequenza con cui scrive un byte al LD-V1000; MAME per le larghezze dei registri dell’AY; il manuale del Pioneer LD-V1000 e l’emulatore Daphne di Matt Ownby, da cui viene la simulazione dell’LD-V1000 di LGL, che il modello della scheda ripete per il lettore finto. Sono fatti del protocollo e dati, non byte copiati.

Da loro abbiamo imparato che cosa conviene provare (CPU, somme, RAM, interrupt, porta del lettore, AY, dip) e quali errori evitare. I loro numeri per i chip sospetti sono giusti sugli schemi ma incompleti: nel manuale, per ogni codice, ci sono anche i chip che lo schema mette in strada e che quelle fonti non citano. Credito a Cinematronics (1983), a Shaun D. Wood e ad Alessandro Bolgia per quello che coincide.

Piedini, chip e porte del manuale sono letti dal manuale di servizio e dagli schemi della scheda 72-12035-01: Operation and Maintenance Manual for Cinematronics Laser Disc Games (9 gennaio 1984, schemi nelle revisioni E e K) e Dragon’s Lair Troubleshooting Manual (1983). Per la Rev-A (pag. 34): lo schema rev A del manuale operativo di Dragon’s Lair del 1983, il bollettino di servizio Cinematronics 84-2 (23 aprile 1984), che dà la modifica per l’LD-V1000, e la pagina sulla conversione PR-7820 / LD-V1000 del Dragon’s Lair Project. Per la Merlin e per la Arthur: le istruzioni di installazione di Wood (Merlin Installation, Arthur Installation).

### Segnalare quello che vedi

Il manuale ha un foglio apposta, il foglio di riparazione (pag. 48-49), e otto domande brevi (pag. 52, «Domande aperte»). Come riportare quello che vedi in una issue di questo progetto lo dice il [README del progetto](../README.md#segnalare-quello-che-vedi).

### Autori e licenza

Alan D'Angelo & Claude AI · phenoma.org. Opera amatoriale e non commerciale. Licenza: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/); il testo legale completo è nel file [LICENSE](../LICENSE) del progetto.

---

## English

The diagnostic EPROM for the Cinematronics Dragon’s Lair and Space Ace board (72-12035-01), version **v1f**: all the stages, 0 to 8. In the EPROM the signature “PHENOMA DIAG v1” is at address 1D80 and, right after it, at 1D90, there is the string “v1f GRADINI 0-8 06DIC2026” (GRADINI is Italian for “stages”).

> **Status as of December 8, 2026.** The v1f is tested on the model (our computer model of the board), in LGL, the emulator, and on real boards, only with the Merlin (manual, p. 42): never with a real player or with the images for the original ROM board and the Arthur (p. 47). The v1f has run on real boards only since Dec 8 (the v1e since Nov 29: pp. 2 and 42). The page references in this file are those of the manual.

### In this folder

| Path | Contents |
|---|---|
| [`rom/`](rom/) | the four v1f images and [`SOMME.txt`](rom/SOMME.txt) (md5, crc32 and checksums) |
| [`manuale/`](manuale/) | the user manual, draft 7 (December 8, 2026), in Italian and English |
| [`VERSIONI.md`](VERSIONI.md) | the version history |

The file and folder names are in Italian: SOMME = checksums, manuale = manual, VERSIONI = versions.

### How to use it, in short

From the manual’s cover (p. 1):

1. Read “Before you start” (pp. 2-3): cabinet powered off, coin counter and laserdisc player disconnected, first on a good board.
2. Choose your board’s file (p. 4), program (burn) it, read the EPROM back with the programmer.
3. Power on and follow the entry tree (p. 5): each answer sends you to a page. Each step has its own page; write what you see on the worksheet (p. 48).

The tools (the EPROM programmer, a multimeter with a frequency function and the others on the list): p. 3.

### Which file for which board

As the manual says on pp. 3-4. The files are in [`rom/`](rom/).

| Board and chip | File | Manual’s note |
|---|---|---|
| Original stock ROM board (Dragon’s Lair, Space Ace): a 2764 (8 KB) in U1 | `PHENOMA_DIAG_v1f_cinematronics_8K.bin` | The EPROM goes in U1 (the first socket: it responds to addresses 0000-1FFF), in place of the game EPROM. The other four (U2-U5) stay where they are: stage 8 looks at them. |
| Stock or combined board, with a 27128 (16 KB) | `PHENOMA_DIAG_v1f_cinematronics_16K.bin` | The same 8 KB image written twice (inferred from the pinout, not tested; on the combined board the switch can be in either position). |
| Stock board with a 27256 (32 KB) | `PHENOMA_DIAG_v1f_cinematronics_32K.bin` | The same 8 KB image written four times (inferred from the pinout, not tested). |
| Merlin (Wood’s board, the same for versions 1000, 8000 and Dx; it replaces the ROM board): a 27C040 or 27C4001 (512 KB) | `PHENOMA_DIAG_v1f_merlin_512K.bin` | Eight identical copies: eight 64 KB banks, each with the 8 KB image and FF for the rest (we do not know which bank the Merlin presents at power-up: with eight copies it does not matter). The EPROM goes on the Merlin in place of Wood’s; as long as ours is installed there is no menu and no games: to play, put the previous EPROM back. |

On a real board, as far as we know, only the Merlin image has run (the v1e and the v1f: p. 42). The table on p. 4 also lists an image for the Arthur, Wood’s main board: it is “not what this manual is for”, it is an “authors’ calibration image, not supplied with this manual”, and it is not in this folder. The Merlin’s 8 KB image is not the one in the 8K file: it does not run the same tests (p. 4) and its checksum is 1F00 (on the scoreboard, 017400).

### Checksums and md5

Before programming, check the md5; afterwards, read the chip back and check the checksum and the signature (pp. 3-4).

| File | Bytes | 16-bit checksum | 32-bit checksum | md5 |
|---|---|---|---|---|
| `PHENOMA_DIAG_v1f_cinematronics_8K.bin` | 8192 | 1100 | 000C1100 | `b16ef9d810a5d0cc51d805c70ede9e85` |
| `PHENOMA_DIAG_v1f_cinematronics_16K.bin` | 16384 | 2200 | 00182200 | `240ad9f2cf1e01a141837da7f3641120` |
| `PHENOMA_DIAG_v1f_cinematronics_32K.bin` | 32768 | 4400 | 00304400 | `b123757674f1f098660825d49ebdbb05` |
| `PHENOMA_DIAG_v1f_merlin_512K.bin` | 524288 | F800 | 0759F800 | `ca5514370bac6b6c5d1be74053abb3dc` |

The checksum the programmer gives is that of the whole chip, and it depends on the chip. The scoreboard, with code 29, shows the computed checksum of only the 8 KB the CPU sees, in octal (six digits): compare it with the expected value, which is always the same whatever the chip: 010400 for the main image (= 1100), 017400 for the Merlin (= 1F00). With a 27128 the programmer says 2200, but the scoreboard’s expected value stays 010400: that is correct.

The checksums changed with the v1f (p. 3): main image 2764 1100 (was 1F00), 27128 2200 (was 3E00), 27256 4400 (was 7C00); Merlin 27C040 F800 (was F000). A matching checksum is not enough: 1100 was also the main image v1c; 1F00 is both the Merlin v1f at 8 KB and the main image v1e at 8 KB. Look at the string at 1D90.

The crc32 is also in [`rom/SOMME.txt`](rom/SOMME.txt); from the `rom/` folder, `md5sum -c SOMME.txt` checks the four files (Linux and Git Bash). On Windows, in PowerShell, `Get-FileHash -Algorithm MD5 <file>`; on macOS, `md5 <file>`: then compare with the table above.

### What the ROM tests

Nine stages, 0 to 8, plus the summary (90). A stage is a group of tests (0-8). A step is the two-digit number you read in credits: the first digit is the stage (11 = stage 1, step 1). From the manual, p. 7:

| Stage | What it tests | Pages |
|---|---|---|
| 0 · CPU and EPROM | The lamp test; the basic registers and the A8-A12 lines; the EPROM checksum first (code 29); then the CPU, the data lines and A0-A7. | 12-15 |
| 1 · Wait and decode | J2, two waves on J2-5 (the crystal, then WAIT) and listening to the player: J1 lights only if the ROM knows it is idle. | 16-18 |
| 2 · RAM | U3: data lines, address lines, every cell; the mirrors only on the Merlin. If it finds a fault it repeats the test in a loop. | 19-22 |
| 3 · Scoreboard | Every character on every digit, 25 seconds: to look at, the ROM does not judge. | 23 |
| 4 · Controls | Nothing pressed? “Press START 1 if you have the controls”, then one control at a time (with no answer in 10 seconds the stage is skipped: it is not a fault); the Space Ace skill buttons (optional); the coin counter, only on request: a single click. | 25-27 |
| 5 · Interrupt | The measured period and its class: 32.768 · 16.384 · 8.192 · 4.096 ms (all four mean a good board), or a fault. | 28-29 |
| 6 · Sound and DIP switches | The AY registers written and read back (the CPU judges); four sounds to listen to; DIP switch banks A and B, live. | 30-31 |
| 7 · Player | The ROM listens and recognizes by itself: J1 idle, LD-V1000 or Dexter, serial Pioneer. Disc motion only if you press START 1. | 32-37 |
| 8 · The other EPROMs | The checksum of each socket U2-U5, the recognized version (DL or Space Ace). Only with the original ROM board: it is not on the Merlin. | 38-40 |
| 90 · Summary and menu | One letter per stage (P passed, E error, H to look at, - not run), then the faults one at a time; with the controls, the menu. | 41 |

What the ROM cannot see, and what has not been tested: pp. 46-47 of the manual.

### Before replacing a chip

- **E73 type 1 with the player disconnected**: remove the LED plug; then, before replacing U20 or U21, a 4.7 kΩ from J1-16 to +5 V and several power-ups: if E73 goes away, that part is healthy (remove the resistor); if not, it is the board (seen on one board only: pp. 33 and 37).
- **E74 “314 063” on an unmodified Rev-A** (80-12035-01, no revision letter): not a fault (seen on one board only: Dec 8, v1f). On that board any other E74 is a fault, and an LD-V1000 (or a Dexter in LD-V1000 mode) must never be connected to it; on a Rev-C or an already modified Rev-A, 314 063 is a fault too (pp. 34 and 35).

### Where it has been tested

The v1f is tested on the model (the computer model of the board), in LGL, the emulator, and on real boards, only with the Merlin. Until Nov 29, PHENOMA DIAG was tested only on the computer; since then the v1e, and since Dec 8 the v1f, have run on real boards, always with the Merlin. Each row says what is read (on the scoreboard, in a photo, in a video), measured or inferred. From the manual, p. 42:

| When · where | What was seen (read, unless stated otherwise) |
|---|---|
| Nov 29, morning · a Dragon’s Lair / Space Ace main board, in a cabinet | The run up to step 66 (in a video), as on p. 8; class 032768, 32.770 ms (measured: p. 28); the four sounds at 439.5 · 879.0 · 1758.0 Hz and the hiss, measured from the audio of the video, not with a frequency counter (p. 31) |
| Nov 29, evening · same board (same DIP settings and interrupt period), on a bench | The whole run up to 90: 72 with kind 0, 75, summary H-PHH, no fault; the LEDs with the Merlin (p. 9); when cold it often does not start, and we do not know the cause yet (p. 45) |
| Dec 6 · second board | E61 type 1, 107 E 052300 1 61, summary H-PEH (stage 7 is “H”: no error at stage 7); AY (U19) replaced, stage 6 passes |
| Dec 6 · third board | E74 type 1, 1 E 252314 1 74 (v1e, Merlin) |
| Dec 7-8 · fourth board (a US board) | E73 type 1, 1 E 000000 1 73, with the player disconnected: nothing connected to J1; with the v1e on Dec 7 (Merlin) and with the v1f on Dec 8. X = Y = 000: no low sample on the strobes. U20 is the original 74LS244 (reported). With a 4.7 kΩ from J1-16 to +5 V: no E73 in 4 power-ups in a row (Dec 8, reported). Inferred: that part of the board is healthy and the ROM is too strict with J1-16 open, which has no pull-up on the main board (p. 37); one board only, not a rule. If the resistor changes nothing: pp. 33 and 37. |
| Dec 8 · an unidentified board, with the Merlin (from a video) | The run up to 90 with the v1f, with no controls and no player: every code and every timing as on the model (power-on to 90: 108.4 s); summary H-PHH, no fault; the sounds of steps 62-65 are not heard. |

The Dec 6 E61 (second board) is the first real fault found and repaired with PHENOMA DIAG (p. 42).

How it was tested (manual, p. 50):

- On the computer model of the board (the v1f), which simulates board 72-12035-01 with simulated faults (stuck lines, dead chips, shorts, swaps, lines that fail intermittently, wrong bytes), and with simulated players: LD-V1000 and serial Pioneer.
- In LGL, the emulator (the v1f, on December 7, and the v1e before): the v1f in LGL performs the same runs as the v1e, and the EPROM runs as on the model, except for the emulator’s limits (p. 47). The E74 never starts in LGL (there is always a player): on the computer only the model judges it.
- On real boards (the v1e and the v1f; at least four boards tested by Alessandro, always with the Merlin): November 29, December 6, 7 and 8, 2026, p. 42. A real player, with any version: never. The v1f, so far, only with the Merlin: never with the images for the original ROM board and for the Arthur.

On real boards (the v1e and the v1f, Merlin: p. 42): the runs up to 90 (Nov 29, Dec 8), an E61 repaired, E74 and E73. Never, as far as we know: a real player, the controls, stage 8, the main and Arthur images (p. 47). The main image is the one for the original ROM board (p. 4).

### The manuals

| File | Edition | Pages |
|---|---|---|
| [`manuale/PHENOMA_DIAG_manuale_bozza7.pdf`](manuale/PHENOMA_DIAG_manuale_bozza7.pdf) | Italian: Manuale d’uso · bozza 7 · 8 dicembre 2026 (the reference) | 52 |
| [`manuale/PHENOMA_DIAG_manual_draft7_EN.pdf`](manuale/PHENOMA_DIAG_manual_draft7_EN.pdf) | English: User manual · draft 7 · December 8, 2026 | 52 |

The two editions have the same pages and the same page numbers. If they disagree, the Italian is the reference. They are drafts: the [project README](../README.md#reporting-what-you-see) explains how to report what you see.

### What we owe

From the credits page of the manual (p. 50). What we owe to others, item by item. None of their code was copied: every instruction of PHENOMA DIAG is written from scratch.

To Alessandro Bolgia, for the idea and for the tests:

- The request and the idea: a “staged” diagnostic EPROM (Italian: “a gradini”), with a sign of life measurable with the multimeter even before the scoreboard (November 15, 2026).
- The tests on real boards, which the model cannot do: the whole run up to 90 with the v1e, on November 29, on his bench, with the Merlin and the LEDs, and with the v1f, on December 8, in a video (p. 42).
- The photos and the repairs: the photos of December 6, 7 and 8 (E61, E74 and E73) and the replaced AY, which confirmed the E61: the first real fault found and repaired with PHENOMA DIAG.
- The answers and the questions that changed the ROM: the photo of the E74 of the third board led to the v1f (p. 35).
- Hermes, his hexter/sony/sony.py: the serial protocol of the Pioneer players that we studied (none of his bytes were copied).

To Shaun D. Wood, for his work:

- The DLdiag of 2018 (“Dragon’s Lair Diagnostics - Redo”), with its table of suspect chips and its fault chart.
- The Merlin-8000 and the Arthur, his boards that the ROM runs on: the Merlin has already run on real boards, with the v1e and the v1f (p. 42); the image for the Arthur not yet.
- His firmware, which we studied: the serial port and the bank register (none of his bytes were copied).
- The installation instructions (Merlin Installation, Arthur Installation).
- The switch charts from his website, one for each version of his boards.

### Study sources

From the next page of the manual (p. 51). These sources were studied to understand what is worth testing, where to look, which mistakes to avoid. None of their code was copied: every instruction of PHENOMA DIAG is written from scratch.

- The 1983 Cinematronics factory test (LAIRTST3 and LAIRTST6, “GoNoGo”) and the 1983 Dragon’s Lair manual, with its table of codes and suspect chips.
- The DLdiag by Shaun D. Wood (2018, “Dragon’s Lair Diagnostics - Redo”), with its table of suspect chips, and Wood’s firmware for the serial port and for the bank register of the Merlin and the Arthur.
- Hermes by Alessandro Bolgia (hexter/sony/sony.py): the serial protocol of the Pioneer players (three-wire cable, inverted logic, 8N1, 4800 or 9600 baud, ?P).
- The Pioneer LD-V4400 guide (Programmer’s Reference Guide, p. 2-12), the service manual of the Pioneer LD-V4300D and LGL’s Pioneer 4400 simulation (the simulated player of the model, ours): for the serial speed and the answers to ?P. Protocol facts and data, not copied bytes.
- The 1983 Dragon’s Lair F2 game, for the duration of the coin counter pulse and for the sequence it uses to write a byte to the LD-V1000; MAME for the widths of the AY registers; the Pioneer LD-V1000 manual and the Daphne emulator by Matt Ownby, from which comes LGL’s LD-V1000 simulation, which the board model repeats for the simulated player. These are protocol facts and data, not copied bytes.

From them we learned what is worth testing (CPU, checksums, RAM, interrupt, player port, AY, DIP switches) and which mistakes to avoid. Their numbers for the suspect chips are correct per the schematics but incomplete: in the manual, for each code, there are also the chips that the schematic puts in the path and that those sources do not mention. Credit to Cinematronics (1983), to Shaun D. Wood and to Alessandro Bolgia where our work matches theirs.

The pins, chips and ports in the manual are read from the service manual and the schematics of board 72-12035-01: Operation and Maintenance Manual for Cinematronics Laser Disc Games (January 9, 1984, schematics in revisions E and K) and Dragon’s Lair Troubleshooting Manual (1983). For the Rev-A (p. 34): the rev A schematic in the 1983 Dragon’s Lair operation manual, Cinematronics Service Bulletin 84-2 (April 23, 1984), which gives the rework for the LD-V1000, and the page on the PR-7820 / LD-V1000 conversion of the Dragon’s Lair Project. For the Merlin and the Arthur: Wood’s installation instructions (Merlin Installation, Arthur Installation).

### Reporting what you see

The manual has a worksheet for this, the repair worksheet (pp. 48-49), and eight short questions (p. 52, “Open questions”). The [project README](../README.md#reporting-what-you-see) explains how to report what you see in an issue of this project.

### Authors and license

Alan D'Angelo & Claude AI · phenoma.org. Amateur, non-commercial work. License: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/); the full legal text is in the project’s [LICENSE](../LICENSE) file.
