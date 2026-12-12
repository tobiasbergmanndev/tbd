# How the user works

> **Status:** proven — collected from sessions with the user · **Last updated:** 2026-12-12

These apply to every stack. Add to them when the user corrects how a session
works; note the date and the reason.

## Environment

- Windows 11. Claude works through Git Bash and Windows PowerShell 5.1.
- **A very long Bash command is rejected before it runs**, for example one heredoc
  script that writes a whole project's files. Write each file with the Write tool and
  keep shell commands short. (2026-12)
- Projects live in `C:\Users\Tobi\Documents\<project>`. Some older experiments
  are in `C:\Users\Tobi\Documents\Workspace\`.
- GitHub account **Toastgeraet**, with SSH remotes (`git@github.com:Toastgeraet/<repo>.git`).
- Uses the Claude desktop app locally, and Claude cloud sessions connected to GitHub.

## Preferences

- **Commit only when asked; push only when asked.** "Commit this" means commit, not
  push. After committing, say whether the branch is ahead of its remote.
- **"Use git from the beginning"** (2026-12, plus-plus-mob-fighter), said while a new
  project was being set up: run `git init` before the first file and commit each working
  step without asking again. It covers local commits in that project only; a GitHub
  repo and pushing still need to be asked for.
- **Don't run long or heavy build steps as routine.** For Godot: "Stop exporting
  the web build every time. I will tell you when I need a web build. Otherwise I
  will just run it from the editor GUI." (2026-09)
- **Large downloads (SDKs, export templates):** offered the choice, the user
  installed Godot's 1.2 GB export templates through the editor GUI rather than
  letting Claude download them. Offer the GUI route first.
- **"Use typical patterns and best practices"** of the stack — idiomatic over clever.
- Wants **verification, not assumption**: run the thing, show screenshots of
  visual work, and say plainly which parts were not checked.
- When asked a question ("is it possible…?"), answer it. Don't start building
  until asked ("not yet" means not yet).
- **Native builds on the PC, from a cloud session:** asked how the APK should be
  delivered, the user chose "source only" over building in the container or
  in CI. They export from the editor. Near the session's usage limit, they asked
  for "all the steps I can and must do on my PC" — give a numbered, copy-paste
  list with exact paths, and expect follow-up screenshots of the editor's error
  lines. (2026-11, rechen-trainer)
- **Releases:** SemVer tags `vX.Y.Z` (annotated), matching the app's version
  name; a GitHub Release with the APK attached, marked *Pre-release* while it is
  debug-signed. (2026-11)
- **Answers questions with screenshots** of the editor or GitHub ("which export
  button?", "does this look okay?"). Answer what the screenshot shows: name the
  exact button or line.
