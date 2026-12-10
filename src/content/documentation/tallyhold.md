---
title: Tallyhold
description: A 2D pixel-art tower-building civilisation game. Grow one tall building a floor at a time, and its residents react to what you build.
date: 2026-12-10
tags: [game, godot, csharp, gdscript, pixel-art, simulation]
draft: false
atUri: "at://did:plc:ofrbh253gwicbkc5nktqepol/site.standard.document/3n4czqo34ic26"
---

[Tallyhold](https://github.com/ewanc26/tallyhold) is a 2D pixel-art tower-building civilisation game. You grow one tall building a floor at a time, and its residents react to what you build. The design is in the project's brief.

## Status

Milestone 1 (the spike) is built: one home floor, residents, an elevator, a day step, a data-driven rule engine, and the C#-to-GDScript day signal.

Milestone 2 slice A adds shop floors (a cafe and other shop types, with stock, demand and restocking) and office floors (jobs, staffing and daily office income). The hidden hive chooses which nearby shop each resident uses and, when the Staff office action is used, both the office and the unemployed resident to fill its open post. It learns both preferences from each day's reward.

Save and load is built, with a main menu and a pause menu, debug save editing and a headless replay harness. The interface uses a generated pixel-art theme. Not yet built: the full template library beyond the current placeholders, and any final art.

The simulation is C# with no Godot types. The front-end is Godot 4.7 with GDScript, plus one C# facade, `SimCore`, that GDScript calls.

## Requirements

- .NET SDK 11.0 (the projects target `net11.0`)
- Godot 4.7, the .NET (mono) build

## Quick start

```sh
dotnet run --project sim/Tallyhold.Sim.Cli -- --data data --seed 42 --days 10 --place home
```

This prints a seeded tower for ten days as JSON. Add `--save run.json` to keep its final state. Open `godot/` in Godot 4.7 and run the project to play.

## Controls

Every control works with a gamepad alone. The left stick or D-pad moves focus between buttons, and A presses the focused one. The game opens on a main menu with Continue, New tower, Load game, Settings, Controls, Credits and support, and Quit. Continue opens the most recently written slot.

Debug builds show a persistent DEBUG BUILD banner. F3 or the right-stick click toggles a diagnostics and save-editing overlay. Key and gamepad bindings live in `data/input/default_bindings.json`; Settings → Remap controls changes them in game.

The tower runs vertically: floors stack upward above the lobby, with one continuous elevator shaft down the left side. When a day resolves, the car visits up to four of that day's floors and returns. The status line under the tower reports the day's elevator trips, arrivals, departures and coins earned.

## Licence

Tallyhold is released under the licence in the repository's `LICENSE` file.
