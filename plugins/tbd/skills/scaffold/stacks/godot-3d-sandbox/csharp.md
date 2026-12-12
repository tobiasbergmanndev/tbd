# Godot 3D sandbox — C# setup

> **Status:** proven · **Last verified:** 2026-12-12, Godot 4.8 stable .NET edition, .NET SDK 11.0.101 · **Proven in:** plus-plus-mob-fighter

## Project setup

The project file, complete. The SDK version must match the Godot version:

```xml
<Project Sdk="Godot.NET.Sdk/4.8.0">
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <EnableDynamicLoading>true</EnableDynamicLoading>
    <RootNamespace>ProjectName</RootNamespace>
    <Nullable>enable</Nullable>
    <Optimize>true</Optimize>  <!-- also for Debug: world generation loops over millions of cells -->
  </PropertyGroup>
</Project>
```

- **`net11.0` works although Godot 4.8 is built for .NET 10.** Its own
  `runtimeconfig.json` files say `net10.0` with `rollForward: LatestMajor`. It ran on
  a machine that has the .NET 11 runtime and no .NET 10.
- **No solution file is needed.** Neither `dotnet build` nor the editor's
  `--build-solutions` asked for one or created one.
- `Godot.NET.Sdk` and `GodotSharp` come from nuget.org on the first build.

In `project.godot`:

```ini
[application]
config/features=PackedStringArray("4.8", "C#", "Forward Plus")

[dotnet]
project/assembly_name="ProjectName"      ; the name of the .csproj

[physics]
3d/physics_engine="Jolt Physics"
common/physics_interpolation=true        ; smooth movement above 60 Hz

[rendering]
anti_aliasing/quality/msaa_3d=2          ; 4x, block edges flicker without it
```

Dotfiles: take them from [`../godot/templates/`](../godot/templates/) and add `bin/`,
`obj/`, `.vs/`, `.idea/` and `/_probe/` to the `.gitignore`. Godot already keeps its
own build output in `.godot/mono/`.

### Scenes written by hand

An exported node reference needs two entries in the `.tscn`, the path and the
property's name in `node_paths`:

```ini
[node name="Player" parent="." node_paths=PackedStringArray("Bricks") instance=ExtResource("6_player")]
Bricks = NodePath("../BrickWorld")
```

`.cs.uid` files appear next to the scripts after the first `--import`. Commit them.

## Pitfalls

- **`ERROR: Cannot instantiate C# script because the associated class could not be
  found … Make sure the script exists and contains a class definition with a name that
  matches the filename`, then the process never exits.** The message sends you looking
  for a typo. The cause is a missing build: seen in a fresh clone with correct code.
  `--import` does not build either. → Run `dotnet build` first, and put a `timeout`
  around every headless run.
- **An edit has no effect, and tests pass on code you just broke.** Run from the
  command line, Godot loads the last built assembly and says nothing about newer
  sources. Only the editor builds by itself. → Chain them: `dotnet build && "$GODOT" …`.
- **Throwaway code ends up in the game.** The SDK compiles every `.cs` file below the
  project folder, including a gitignored `_probe/`. → Delete the probe folder when
  done, then build and test once more without it.

## Fast start-up loops

Generating the world runs its hot loops exactly once, so the runtime never gets to
replace its quick first compilation with optimised code.

What was tried on a world of 50,000 blocks:

| Change | Generation time |
| --- | --- |
| Starting point, already with `<Optimize>true</Optimize>` | 2.4 s |
| Skipping noise calls far from the terrain surface | 2.4 s, no gain |
| Skipping cells already filled by a larger block as a whole, **and** `[MethodImpl(MethodImplOptions.AggressiveOptimization)]` on the hot methods | 1.5 s |

The last two changes were measured together, so their shares are unknown. Print the
elapsed time after each generation step first: the mountain took over half the time,
and the guess about noise was wrong.
