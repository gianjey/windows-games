# windows-games

**English** | [Italiano](README.it.md)

## About this repository

This repository is a fork of [stahta01/windows-games](https://github.com/stahta01/windows-games), which is in turn a fork of [nonameentername/windows-games](https://github.com/nonameentername/windows-games), the original project by Werner R. Mendizabal. It contains three small games for Windows written in C++ and drawn with WinBGIm, a version for Windows of the Borland BGI graphics library; the header of the library names its authors (Grant Macklem, Gregory Schmelter, Alan Schmidt, Ivan Stashak and Michael Main, University of Colorado at Boulder) and its version, 6.0 of August 2004. The repository has no license file. Apart from the Makefile corrections described below, this fork does not change the code: it adds this section, the Italian page `README.it.md` and five screenshots in `images`.

| Folder or file | Content |
| --- | --- |
| `battleship` | `final.cpp` (769 lines), built as `Battle Spaceship.exe`: a battleship game against the computer on two 10×10 grids; ships are placed and shots are fired by clicking with the mouse. 14 `.wav` sounds. |
| `celda` | `final.cpp` (2783 lines), built as `final.exe`: an adventure on a 5×5 map of screens, each a grid of 6×10 cells. The player moves with the arrow keys, finds items (raft, axe, hammer, shield, potions) and fights monsters, up to a boss, in turn-based battles with melee attacks and Fire, Water and Earth magic. 12 `.wav` sounds. |
| `tetris` | `tetris.cpp` (591 lines), built as `tetris.exe`: Tetris played with the arrow keys, with score, line count and preview of the next shape. |
| `WinBGIm` | The library: sources and the Makefile that builds `libbgi.a` in `src`, the header `graphics.h` in `include`, a small test program in `all-tests` and Code::Blocks projects in `build`. |
| `build` | `tetris.cbp`, a Code::Blocks project for Tetris. |
| `images` | The 7 screenshots of the original README, shown below, and the 5 taken on 30 December 2026 (`build-*.png`). |
| `Makefile`, `Dockerfile`, `docker-compose.yml` | Build from Linux with the MinGW-w64 cross compiler (`i686-w64-mingw32-g++`), directly or inside an Ubuntu container. |

Each game is a single source file and opens a 500×500 window.

The commits of the stahta01 fork (author "Tim S") moved the WinBGIm files into the `src` and `include` subfolders and added the Code::Blocks projects. After that change the Makefiles of the three games still ran `make` in `../WinBGIm` and looked for the header and the library there, so `make` stopped. On 29 December 2026 they were corrected in this copy: they now use `../WinBGIm/src` for the library and `../WinBGIm/include` for the header, and `WinBGIm/src/Makefile` no longer stops when `graphics.h` is missing from `src` (it copies it there from `winbgim.h`).

The same day the whole build was run on Windows in a copy of the repository, with the top-level `Makefile` and the 32-bit MinGW-w64 compiler (`i686-w64-mingw32-g++` 16.2, `mingw32-make`). That MinGW package has no `i686-w64-mingw32-ar`, so `make` was called with `AR=ar`. `libbgi.a` is created and the three games link: `battleship/Battle Spaceship.exe`, `celda/final.exe` and `tetris/tetris.exe`, all 32-bit executables; the test program in `all-tests` was also compiled and linked by hand. The compiler gives 174 warnings and no errors: 173 are string constants passed as `char*`. The build on Linux and the one in Docker were not tried, and neither were the Code::Blocks projects.

**Run check, 30 December 2026.** The three executables built the day before were started on Windows 11, each from a folder holding the executable and `libwinpthread-1.dll` from the same 32-bit MinGW-w64 package: the three executables import that DLL, and Tetris, tried without it, does not start (error 0xC0000135). For Battleship and Celda the `.wav` files were replaced by silent files with the same names, so the sound was not checked. Since that check, `libwinpthread-1.dll` (70 KB, from the 32-bit MinGW-w64 package used for the build) has been added to the `battleship`, `celda` and `tetris` folders, next to where `make` writes each executable, so the games start right after the build; its licence is in `WINPTHREADS-LICENSE.txt`. A build made with a different MinGW-w64 package may need the DLL of that package instead.

- Battleship draws its animated title ("Battle Spaceship, by Werner and Matt"), then the two 10×10 grids, "Player" and "Computer", and asks whether the spaceship is to be placed vertically or horizontally.
- Celda draws its animated title ("The Legend of Celda") and then the first screen of the map, with the character.
- Tetris shows its title; a key starts the game, the shapes fall and the left arrow moves them.

No game was played further than this.

<table>
<tr>
<td align="center"><img src="images/build-battleship-title.png" width="250" alt="Battleship title: Battle Spaceship, by Werner and Matt"><br>Battleship: title</td>
<td align="center"><img src="images/build-battleship-grids.png" width="250" alt="Battleship: the Player and Computer grids and the question about the direction of the spaceship"><br>Battleship: the two grids</td>
<td align="center"><img src="images/build-celda-title.png" width="250" alt="Celda title: The Legend of Celda, by Werner and Matt"><br>Celda: title</td>
</tr>
<tr>
<td align="center"><img src="images/build-celda-map.png" width="250" alt="Celda: a map screen with trees, rocks, water, a hut and the character"><br>Celda: first screen of the map</td>
<td align="center"><img src="images/build-tetris-title.png" width="250" alt="Tetris title with the line Hit any key to start"><br>Tetris: title</td>
<td></td>
</tr>
</table>

*Screenshots taken on 30 December 2026 from the windows of the executables built from this repository.*

---

#windows-games

![Celda](./images/celda-1.png)
![Celda](./images/celda-2.png)
![Celda](./images/celda-3.png)
![Battleship](./images/battleship-1.png)
![Battleship](./images/battleship-2.png)
![Tetris](./images/tetris-1.png)
![Tetris](./images/tetris-2.png)


This project uses http://winbgim.codecutter.org/

Requires the following depenencies:

    sudo apt-get install make mingw-w64

To build the games:

    make

Optionally build using docker:

    alias make='docker-compose run --rm make'
    make

The compiled games can then be run in windows or using wine:

    wine 'battleship/Battle Spaceship.exe'
    wine celda/final.exe
    wine tetris/tetris.exe
