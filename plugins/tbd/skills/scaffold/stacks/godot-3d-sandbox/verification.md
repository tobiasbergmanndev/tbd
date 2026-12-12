# Godot 3D sandbox — tests and screenshots

> **Status:** proven · **Last verified:** 2026-12-12, Godot 4.8 stable .NET edition · **Proven in:** plus-plus-mob-fighter

Probe scenes, log files and the other headless basics are the same as in the 2D stack:
[../godot/verification.md](../godot/verification.md#probe-scenes). This file covers what
C# and 3D change. **Run `dotnet build` before every run**, or you test the old code
([why](csharp.md#pitfalls)).

## A test scene that plays the game

One scene, no test framework. It checks the block grid first, then loads the real main
scene and presses the real input actions:

```csharp
public partial class TestRunner : Node
{
    private int _failures;

    public override async void _Ready()
    {
        try
        {
            GridRules();                       // plain data, no scene needed
            _main = GD.Load<PackedScene>("res://scenes/main.tscn").Instantiate<Main>();
            AddChild(_main);
            await Frames(30);
            await PlayerWalks();               // and so on
        }
        catch (Exception e)
        {
            GD.PrintErr(e);                    // without this, an error means a hang
            _failures++;
        }
        GetTree().Quit(_failures == 0 ? 0 : 1);
    }

    private async Task Hold(string action, int frames)
    {
        Input.ActionPress(action);
        await Frames(frames);
        Input.ActionRelease(action);
    }

    private async Task Frames(int count)
    {
        for (int i = 0; i < count; i++)
            await ToSignal(GetTree(), SceneTree.SignalName.PhysicsFrame);
    }
}
```

```bash
timeout 300 "$GODOT" --headless --fixed-fps 60 --path . res://tests/test_runner.tscn
```

`--fixed-fps 60` runs as fast as the CPU allows and still steps 1/60 s per tick, so
"drive for two seconds" is 120 frames.

Checks that found real mistakes: accelerating moves the car towards its nose, steering
left turns it left, every block type can be placed in every orientation, the player gets
through the garden gate and the front door.

Headless runs ignore the mouse. Give actions that depend on a captured mouse a public
method, such as `Attack()`, and call that.

## Pitfalls

- **A check fails now and then.** A mob with random behaviour had walked away before the
  car arrived. → `mob.SetPhysicsProcess(false)`, then run the suite five times in a row.
- **Suddenly every placing check fails.** The test broke each block by "hitting what the
  player looks at", and the ray went through a notch in the block and dug up the ground.
  The counts still matched, so the first checks passed. → Remove the exact block you
  placed, and test hitting separately.

## Screenshots

The probe pattern from the 2D stack works in C#: a driver node under `root`, the main
scene loaded by `ChangeSceneToFile`, then one `Camera3D` moved from view to view. Passing
the views in an environment variable saves a rebuild for every new angle.

- **The probe grabs the user's mouse**, because the game captures it on start. → Set
  `Input.MouseMode = Visible` as soon as the scene is loaded.
- **`Engine.GetFramesPerSecond()` reports 7 to 60 FPS in a probe**, where the game really
  ran at 275. The likely reason is that the slow start-up and the screenshots themselves
  are counted in. → Turn v-sync off, wait for things to settle, and time 300 frames
  yourself.
- Take pictures from the player's eye height as well. Holes in walls, a head that shows
  its face on both sides and overflowing help text were invisible from above.
