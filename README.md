# windows-games

**English** | [Italiano](README.it.md)

## About this repository

This repository is a fork of [stahta01/windows-games](https://github.com/stahta01/windows-games), which is in turn a fork of [nonameentername/windows-games](https://github.com/nonameentername/windows-games), the original project by Werner R. Mendizabal. It contains three small games for Windows written in C++ and drawn with WinBGIm, a version for Windows of the Borland BGI graphics library; the header of the library names its authors (Grant Macklem, Gregory Schmelter, Alan Schmidt, Ivan Stashak and Michael Main, University of Colorado at Boulder) and its version, 6.0 of August 2004. The repository has no license file. This fork does not change the code: it only adds this section and the Italian page `README.it.md`.

| Folder or file | Content |
| --- | --- |
| `battleship` | `final.cpp` (769 lines), built as `Battle Spaceship.exe`: a battleship game against the computer on two 10×10 grids; ships are placed and shots are fired by clicking with the mouse. 14 `.wav` sounds. |
| `celda` | `final.cpp` (2783 lines), built as `final.exe`: an adventure on a 5×5 map of screens, each a grid of 6×10 cells. The player moves with the arrow keys, finds items (raft, axe, hammer, shield, potions) and fights monsters, up to a boss, in turn-based battles with melee attacks and Fire, Water and Earth magic. 12 `.wav` sounds. |
| `tetris` | `tetris.cpp` (591 lines), built as `tetris.exe`: Tetris played with the arrow keys, with score, line count and preview of the next shape. |
| `WinBGIm` | The library: sources and the Makefile that builds `libbgi.a` in `src`, the header `graphics.h` in `include`, a small test program in `all-tests` and Code::Blocks projects in `build`. |
| `build` | `tetris.cbp`, a Code::Blocks project for Tetris. |
| `images` | The 7 screenshots shown below. |
| `Makefile`, `Dockerfile`, `docker-compose.yml` | Build from Linux with the MinGW-w64 cross compiler (`i686-w64-mingw32-g++`), directly or inside an Ubuntu container. |

Each game is a single source file and opens a 500×500 window.

The commits of the stahta01 fork (author "Tim S") moved the WinBGIm files into the `src` and `include` subfolders and added the Code::Blocks projects. After that change the Makefiles of the three games still ran `make` in `../WinBGIm` and looked for the header and the library there, so `make` stopped. On 29 December 2026 they were corrected in this copy: they now use `../WinBGIm/src` for the library and `../WinBGIm/include` for the header, and `WinBGIm/src/Makefile` no longer stops when `graphics.h` is missing from `src` (it copies it there from `winbgim.h`).

The same day the whole build was run on Windows in a copy of the repository, with the top-level `Makefile` and the 32-bit MinGW-w64 compiler (`i686-w64-mingw32-g++` 16.2, `mingw32-make`). That MinGW package has no `i686-w64-mingw32-ar`, so `make` was called with `AR=ar`. `libbgi.a` is created and the three games link: `battleship/Battle Spaceship.exe`, `celda/final.exe` and `tetris/tetris.exe`, all 32-bit executables; the test program in `all-tests` was also compiled and linked by hand. The compiler gives 174 warnings and no errors: 173 are string constants passed as `char*`. The executables were not started; the build on Linux and the one in Docker were not tried, and neither were the Code::Blocks projects.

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
