# Hand a run's friction notes on at Land, and close the task window after Run-Shed

`friction-handoff-close-window` · Task · feature, batten, friction, cwd, reed, termwindow, docs

Decision record: [Sketch](decision-friction-handoff-close-window.md)

Depends on: [`raddle-files-released`](design-raddle-files-released.md), [`language-format-lint`](design-language-format-lint.md)

Filed from the Sketch `close-window-after-run-shed`.

Takes: D2, D3, D6 and D7 whole. D3: one `internal/lymdirs` constant names the hub friction directory under the hub's board-level `.lym`, with its `runs/<slug>/` subdirectories and the hub friction lock beside them; the covered-notes record and retry state that sit beside them are named by the part that builds the dobby step (dobby-friction-reflection). D2: the copy function in `internal/friction` (inside its closed import set: standard library, `internal/logger`, `internal/stencil`, `internal/stencilstore`) copies every `*.md` note of a source directory but the reflection report name and the names to skip into a destination run subdirectory its caller names; it first removes leftover temp-named files there, writes each note under a temp name the scan ignores, renames it into place and reports each renamed name to an optional callback; it exports the temp-name test so the dobby part's scan can skip temp names. `Land` (internal/battenshed/land.go) runs the hand-off first in `Call`, before `acquireLandLock`, only when the pair's `loom.friction.model` is set; it polls the hub friction lock with `acquireLandLock`'s doubling interval and pause check, gives up after 10 minutes with a warning, and a failed copy only warns. A new per-row mark named in `runMarkerSuffixes` (rownotice.go) lists the names handed on. battencli wires the seam on `LandDeps`, handing it the live friction directory (`loomengine.LoomFrictionDir`) and the hub friction directory path (PATTERN-cwd-resolution). D6: a `Close-Window` Command row between `Run-Shed` and `Land` in contracts/recipes/batten-recipe.yaml and internal/battenrecipe/names.go; keys `batten.close_window` (true) and `batten.close_window_command` (`{lym} reed detach {task_dir}`, template and board default layer only, as `open_window_command`) in internal/battenshed's ConfigSpec and template.yaml; `lym reed detach` in internal/reedcli over a reedengine detach of every client of the worktree's session, ending no session or server and taking no server lock; `detach-client` joins `optionalSubcommands` in internal/reedengine/probe.go; the window-closed predicate beside `pastOpenWindow` in internal/battencli/arm.go, read by `reopenWindow`. D7: no Close-IDE row and no run place change, stated in the docs. internal/termwindow's claim that a detached attach exits 0 is reworded to what the tmux-tier test records.
Delivers: Every run that reaches `Land` copies its live friction notes into the hub friction directory's `runs/<slug>/` once per note; every task window closes after `Run-Shed` and is not reopened at `Close-Window` or a later row; `lym reed detach`; internal/battenshed/doc.go, `lym batten run`'s help and docs/overview.md's batten section describing `Close-Window`, `Land`'s hand-off and why no `Close-IDE` row exists.
Exports: The `internal/friction` copy function and its temp-name test: production callers battencli's `Land` seam in this part, and the dobby reflection step in dobby-friction-reflection. The hub friction directory constant in `internal/lymdirs`: production callers battencli in this part and the dobby geometry in dobby-friction-reflection. The `LandDeps` hand-off seam: production caller battencli in this part. `batten.close_window` and `batten.close_window_command`: read by the `Close-Window` row and the window-closed predicate in this part. `lym reed detach` and the reedengine detach method: production caller the default `batten.close_window_command` in this part.

The part changes these packages:

- internal/friction (about 140 changed lines)
- internal/lymdirs (about 5 changed lines)
- internal/battenshed (about 310 changed lines)
- internal/battencli (about 180 changed lines)
- internal/battenrecipe (about 30 changed lines)
- contracts/recipes (about 12 changed lines)
- internal/reedcli (about 110 changed lines)
- internal/reedengine (about 120 changed lines)
- internal/termwindow (about 3 changed lines)
- docs (about 15 changed lines)
