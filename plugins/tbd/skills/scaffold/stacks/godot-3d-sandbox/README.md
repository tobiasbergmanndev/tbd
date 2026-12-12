# Godot 3D sandbox block-builder (C#)

> **Status:** proven (runs on the Windows desktop, headless tests) · researched (exports, cloud sessions) · **Last verified:** 2026-12-12, Godot 4.8 stable .NET edition, .NET SDK 11.0.101 · **Proven in:** plus-plus-mob-fighter

A Minecraft-like 3D game in C#: a world of tens of thousands of blocks in several
sizes that the player can walk on, take apart and build with, plus mobs and a
drivable car made from the same blocks.

This is **not** the [`godot`](../godot/README.md) stack. That one is 2D, GDScript
and web-first; almost none of its defaults apply here:

| | `godot` | `godot-3d-sandbox` |
| --- | --- | --- |
| Game | 2D, menus, simulation | 3D block world, first or third person |
| Language | GDScript | C# |
| Godot download | standard edition | **.NET edition** |
| Renderer | GL Compatibility | Forward+ |
| Before every command-line run | `--import` if assets changed | `dotnet build`, always |
| Web and Android | proven | never tried |

## Choose it when

- The world is made of blocks the player can place and remove.
- It targets the desktop and C# is wanted.

Avoid it when:

- The game has to run in a browser or on a phone — neither has been tried with
  this stack, and C# complicates both.
- It is 2D or mostly menus: use [`godot`](../godot/README.md).

## Questions to ask

- One block size or several? Several sizes decide the grid design, see
  [3d.md](3d.md#keep-the-world-as-data).
- Should worlds be saved? plus-plus-mob-fighter doesn't, so nothing here covers it.
- How large is the world? The proven one is a fixed island of 88 × 88 m that is
  generated at start. Endless worlds that load chunks on the way are **researched**.
- Do mobs attack? The proven ones wander, flee and fall apart.

## New project

1. Folder, `git init`, dotfiles and the project file: [csharp.md](csharp.md#project-setup).
2. `project.godot` with the .NET assembly name, Forward+ and Jolt:
   [csharp.md](csharp.md#project-setup).
3. The block grid as plain data, with tests, before any node exists:
   [3d.md](3d.md#keep-the-world-as-data).
4. Chunks that draw and collide the grid: [3d.md](3d.md#draw-many-blocks).
5. A screenshot probe. Look at the world before writing gameplay; light, seams and
   proportions are only visible there.
6. Player, building tool, mobs, vehicles: [3d.md](3d.md#move-characters-over-blocks).
7. A test scene that plays the real game: [verification.md](verification.md).

## Verify

```bash
GODOT="<path to the .NET edition's _console.exe>"

dotnet build                                  # 0 errors; Godot does not do this for you here
"$GODOT" --headless --path . --import         # first run only: imports assets, writes .uid files
"$GODOT" --headless --fixed-fps 60 --path . res://tests/test_runner.tscn   # exit 0
"$GODOT" --headless --editor --path . --build-solutions --quit             # builds the way F5 does
```

Then look at screenshots, see [verification.md](verification.md#screenshots).

## Build and deliver

**researched** — no export has been made. The game was run from the project folder.

## Claude cloud sessions

**researched** — never tried. A session would need the .NET edition of Godot and the
.NET SDK in the container, and Forward+ needs a Vulkan driver there.

## Pitfalls that cost the most time

1. **"Cannot instantiate C# script because the associated class could not be found",
   then the run hangs** — nothing is wrong with the class; `dotnet build` never ran.
   ([csharp.md](csharp.md#pitfalls))
2. **An edit has no effect in a command-line run** — it ran the previous build.
   ([csharp.md](csharp.md#pitfalls))
3. **The car creeps backwards when you accelerate** — `VehicleBody3D` drives towards
   +z. ([3d.md](3d.md#drive-a-car))
4. **Characters stop at every block edge** — `CharacterBody3D` does not climb steps.
   ([3d.md](3d.md#move-characters-over-blocks))
5. **White blocks in the shade look like blue glass** — ambient light taken from the
   sky. ([3d.md](3d.md#light))
6. **A test passes four times and fails the fifth** — a mob wandered off.
   ([verification.md](verification.md#pitfalls))

## Files in this stack

| File | Contents | Status |
| --- | --- | --- |
| `README.md` | this map | |
| [csharp.md](csharp.md) | Project file, settings, build traps, fast start-up loops | **proven** |
| [3d.md](3d.md) | Block grid, drawing, collision, walking, driving, light | **proven** |
| [verification.md](verification.md) | Test scene, screenshots, measuring FPS | **proven** |
