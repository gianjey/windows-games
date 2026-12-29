# windows-games

[English](README.md) | **Italiano**

## Informazioni su questo repository

Questo repository è un fork di [stahta01/windows-games](https://github.com/stahta01/windows-games), a sua volta fork di [nonameentername/windows-games](https://github.com/nonameentername/windows-games), il progetto originale di Werner R. Mendizabal. Contiene tre piccoli giochi per Windows scritti in C++ e disegnati con WinBGIm, una versione per Windows della libreria grafica BGI di Borland; l'intestazione della libreria ne indica gli autori (Grant Macklem, Gregory Schmelter, Alan Schmidt, Ivan Stashak e Michael Main, University of Colorado at Boulder) e la versione, la 6.0 dell'agosto 2004. Il repository non ha un file di licenza. Questo fork non modifica il codice: aggiunge soltanto questa sezione e la pagina in italiano `README.it.md`.

| Cartella o file | Contenuto |
| --- | --- |
| `battleship` | `final.cpp` (769 righe), compilato come `Battle Spaceship.exe`: battaglia navale contro il computer su due griglie 10×10; le navi si piazzano e i colpi si sparano con un clic del mouse. 14 suoni `.wav`. |
| `celda` | `final.cpp` (2783 righe), compilato come `final.exe`: un gioco di avventura su una mappa di 5×5 schermate, ognuna una griglia di 6×10 caselle. Il giocatore si muove con le frecce, trova oggetti (zattera, ascia, martello, scudo, pozioni) e affronta mostri, fino a un boss, in combattimenti a turni con attacchi corpo a corpo e magie di Fuoco, Acqua e Terra. 12 suoni `.wav`. |
| `tetris` | `tetris.cpp` (591 righe), compilato come `tetris.exe`: Tetris giocato con le frecce, con punteggio, conteggio delle righe e anteprima del pezzo successivo. |
| `WinBGIm` | La libreria: sorgenti e Makefile che produce `libbgi.a` in `src`, l'intestazione `graphics.h` in `include`, un piccolo programma di prova in `all-tests` e progetti Code::Blocks in `build`. |
| `build` | `tetris.cbp`, un progetto Code::Blocks per Tetris. |
| `images` | Le 7 schermate mostrate nel README originale. |
| `Makefile`, `Dockerfile`, `docker-compose.yml` | Compilazione da Linux con il cross compiler MinGW-w64 (`i686-w64-mingw32-g++`), direttamente o dentro un container Ubuntu. |

Ogni gioco è un solo file sorgente e apre una finestra di 500×500.

I commit del fork stahta01 (autore "Tim S") hanno spostato i file di WinBGIm nelle sottocartelle `src` e `include` e hanno aggiunto i progetti Code::Blocks. Dopo quella modifica i Makefile dei tre giochi eseguivano ancora `make` in `../WinBGIm` e cercavano lì l'intestazione e la libreria, quindi `make` si fermava. Il 29 dicembre 2026 sono stati corretti in questa copia: ora usano `../WinBGIm/src` per la libreria e `../WinBGIm/include` per l'intestazione, e `WinBGIm/src/Makefile` non si ferma più quando `graphics.h` manca in `src` (lo copia lì da `winbgim.h`).

La verifica fatta quel giorno è parziale. Su Windows, con g++ 15.2 di MinGW-w64 in modalità a 32 bit (`-m32`) al posto di `i686-w64-mingw32-g++`, la libreria si compila e `libbgi.a` viene creata, e i sorgenti dei tre giochi e di `all-tests` si compilano. Gli eseguibili non sono stati collegati né eseguiti, perché sul computer usato mancano le librerie MinGW a 32 bit; la compilazione su Linux e quella in Docker non sono state provate, e nemmeno i progetti Code::Blocks.

Il README originale, in inglese, con le schermate e le istruzioni per compilare, è in [README.md](README.md).
