# windows-games

[English](README.md) | **Italiano**

## Informazioni su questo repository

Questo repository è un fork di [stahta01/windows-games](https://github.com/stahta01/windows-games), a sua volta fork di [nonameentername/windows-games](https://github.com/nonameentername/windows-games), il progetto originale di Werner R. Mendizabal. Contiene tre piccoli giochi per Windows scritti in C++ e disegnati con WinBGIm, una versione per Windows della libreria grafica BGI di Borland; l'intestazione della libreria ne indica gli autori (Grant Macklem, Gregory Schmelter, Alan Schmidt, Ivan Stashak e Michael Main, University of Colorado at Boulder) e la versione, la 6.0 dell'agosto 2004. Il repository non ha un file di licenza. A parte le correzioni ai Makefile descritte più sotto, questo fork non modifica il codice: aggiunge questa sezione, la pagina in italiano `README.it.md` e cinque schermate in `images`.

| Cartella o file | Contenuto |
| --- | --- |
| `battleship` | `final.cpp` (769 righe), compilato come `Battle Spaceship.exe`: battaglia navale contro il computer su due griglie 10×10; le navi si piazzano e i colpi si sparano con un clic del mouse. 14 suoni `.wav`. |
| `celda` | `final.cpp` (2783 righe), compilato come `final.exe`: un gioco di avventura su una mappa di 5×5 schermate, ognuna una griglia di 6×10 caselle. Il giocatore si muove con le frecce, trova oggetti (zattera, ascia, martello, scudo, pozioni) e affronta mostri, fino a un boss, in combattimenti a turni con attacchi corpo a corpo e magie di Fuoco, Acqua e Terra. 12 suoni `.wav`. |
| `tetris` | `tetris.cpp` (591 righe), compilato come `tetris.exe`: Tetris giocato con le frecce, con punteggio, conteggio delle righe e anteprima del pezzo successivo. |
| `WinBGIm` | La libreria: sorgenti e Makefile che produce `libbgi.a` in `src`, l'intestazione `graphics.h` in `include`, un piccolo programma di prova in `all-tests` e progetti Code::Blocks in `build`. |
| `build` | `tetris.cbp`, un progetto Code::Blocks per Tetris. |
| `images` | Le 7 schermate mostrate nel README originale e le 5 riprese il 30 dicembre 2026 (`build-*.png`). |
| `Makefile`, `Dockerfile`, `docker-compose.yml` | Compilazione da Linux con il cross compiler MinGW-w64 (`i686-w64-mingw32-g++`), direttamente o dentro un container Ubuntu. |

Ogni gioco è un solo file sorgente e apre una finestra di 500×500.

I commit del fork stahta01 (autore "Tim S") hanno spostato i file di WinBGIm nelle sottocartelle `src` e `include` e hanno aggiunto i progetti Code::Blocks. Dopo quella modifica i Makefile dei tre giochi eseguivano ancora `make` in `../WinBGIm` e cercavano lì l'intestazione e la libreria, quindi `make` si fermava. Il 29 dicembre 2026 sono stati corretti in questa copia: ora usano `../WinBGIm/src` per la libreria e `../WinBGIm/include` per l'intestazione, e `WinBGIm/src/Makefile` non si ferma più quando `graphics.h` manca in `src` (lo copia lì da `winbgim.h`).

Lo stesso giorno l'intera compilazione è stata eseguita su Windows in una copia del repository, con il `Makefile` principale e il compilatore MinGW-w64 a 32 bit (`i686-w64-mingw32-g++` 16.2, `mingw32-make`). Quel pacchetto MinGW non ha `i686-w64-mingw32-ar`, quindi `make` è stato chiamato con `AR=ar`. `libbgi.a` viene creata e i tre giochi si collegano: `battleship/Battle Spaceship.exe`, `celda/final.exe` e `tetris/tetris.exe`, tutti eseguibili a 32 bit; anche il programma di prova in `all-tests` è stato compilato e collegato a mano. Il compilatore emette 174 avvisi e nessun errore: 173 riguardano costanti stringa passate come `char*`. La compilazione su Linux e quella in Docker non sono state provate, e nemmeno i progetti Code::Blocks.

**Prova di esecuzione, 30 dicembre 2026.** I tre eseguibili compilati il giorno prima sono stati avviati su Windows 11, ciascuno da una cartella con l'eseguibile e `libwinpthread-1.dll` dello stesso pacchetto MinGW-w64 a 32 bit: i tre eseguibili importano quella DLL e Tetris, provato senza, non parte (errore 0xC0000135). Per Battleship e Celda i file `.wav` sono stati sostituiti da file silenziosi con gli stessi nomi, quindi l'audio non è stato verificato. Dopo quella prova `libwinpthread-1.dll` (70 KB, dal pacchetto MinGW-w64 a 32 bit usato per la compilazione) è stata aggiunta nelle cartelle `battleship`, `celda` e `tetris`, accanto al punto in cui `make` scrive ciascun eseguibile, così i giochi partono subito dopo la compilazione; la sua licenza è in `WINPTHREADS-LICENSE.txt`. Una compilazione fatta con un altro pacchetto MinGW-w64 può richiedere la DLL di quel pacchetto.

- Battleship disegna il titolo animato ("Battle Spaceship, by Werner and Matt"), poi le due griglie 10×10, "Player" e "Computer", e chiede se l'astronave va messa in verticale o in orizzontale.
- Celda disegna il titolo animato ("The Legend of Celda") e poi la prima schermata della mappa, con il personaggio.
- Tetris mostra il titolo; un tasto avvia la partita, i pezzi cadono e la freccia sinistra li sposta.

Nessun gioco è stato giocato oltre questo punto.

<table>
<tr>
<td align="center"><img src="images/build-battleship-title.png" width="250" alt="Titolo di Battleship: Battle Spaceship, by Werner and Matt"><br>Battleship: titolo</td>
<td align="center"><img src="images/build-battleship-grids.png" width="250" alt="Battleship: le griglie Player e Computer e la domanda sulla direzione dell'astronave"><br>Battleship: le due griglie</td>
<td align="center"><img src="images/build-celda-title.png" width="250" alt="Titolo di Celda: The Legend of Celda, by Werner and Matt"><br>Celda: titolo</td>
</tr>
<tr>
<td align="center"><img src="images/build-celda-map.png" width="250" alt="Celda: una schermata della mappa con alberi, rocce, acqua, una capanna e il personaggio"><br>Celda: prima schermata della mappa</td>
<td align="center"><img src="images/build-tetris-title.png" width="250" alt="Titolo di Tetris con la riga Hit any key to start"><br>Tetris: titolo</td>
<td></td>
</tr>
</table>

*Schermate riprese il 30 dicembre 2026 dalle finestre degli eseguibili compilati da questo repository.*

Il README originale, in inglese, con le schermate e le istruzioni per compilare, è in [README.md](README.md).
