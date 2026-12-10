---
title: Paintbrush
description: An esoteric programming language whose source code is surrealist pixel art. Every picture is a working program, and every one prints the same greeting.
date: 2026-12-10
tags: [esoteric, language, compiler, c, cpp, pixel-art]
draft: false
atUri: "at://did:plc:ofrbh253gwicbkc5nktqepol/site.standard.document/3n4czqo4fzg2c"
---

[Paintbrush](https://github.com/ewanc26/paintbrush) is an esoteric programming language whose source code is pixel art. You are not meant to be able to read it. Every picture is a working program, and all of them print the same greeting.

## How a painting is a program

1. The square is a grid of 5×5 cells that touch edge to edge.
2. Cells are read left to right, top to bottom, wrapping like text.
3. Each cell uses two colours. The **pattern** they make is the token. Every instruction, name and piece of data is a pattern, and they all look alike.
4. The colours mean nothing, so they are free to be a picture.
5. An end pattern finishes the program. It then wraps round and repeats until the square is full.

By default each program dreams its own scene in one of the first eighteen layouts. The others are chosen with `--layout`. Each layout belongs to one theme and draws only on that theme's components.

| Theme | Components |
|---|---|
| Surreal | weeping eye, melting clock, drifting fish, doorways, stairs, orbs |
| Pagan and Celtic | triskele, triple moon, antlered god, ogham stones, tree of life, knotwork |
| Countryside | sun and moon, birds, mountains, firs, cacti, boats, planets, towers |
| Blocky | cubes, ore, lava, portals, square suns and sheep |
| Deep sea | coral, sunken hulls, vents, kelp, sunlight shafts, glowing specks |
| Frozen north | aurora, spruce, a lit cabin, the moon, ice cracks, ice spires, snowfall |
| Gothic | masonry, rose windows, lancets, candles, gargoyles, parapets, vaulted ribs |

You can also hide the program in a picture of your own.

## Build

You need a C++20 compiler and CMake. The compiled output needs a C11 compiler at run time. Tests also need Python 3.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
```

The binary is `build/paintbrush`.

## Usage

```sh
paintbrush examples/hello.png --run                 # compile and run
paintbrush examples/hello.png --run --cc clang      # or set PAINTBRUSH_CC
paintbrush examples/hello.png -o hello.c            # emit C
paintbrush examples/hello.pbt --run                 # run text, with line numbers
paintbrush asm examples/hello.pbt -o hello.png      # paint a program
paintbrush asm hello.pbt -o hello.png --seed 7      # dream it differently
paintbrush asm hello.pbt -o hello.png --layout overworld
paintbrush layouts                                  # list the layouts
paintbrush asm hello.pbt -o hello.png --onto art.png --cells 128
paintbrush dis hello.png                            # read a painting
paintbrush zoom hello.png 3 hello_big.png           # enlarge for viewing
paintbrush patterns                                 # list instruction patterns
```

## Licence

Paintbrush is licensed under the [GNU Affero General Public License v3.0](https://github.com/ewanc26/paintbrush/blob/main/LICENSE).
