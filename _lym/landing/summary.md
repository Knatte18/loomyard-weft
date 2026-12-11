# Hand friction notes on at Land and close the window after Run-Shed

Batten's `Land` row now copies the task worktree's live friction notes into a hub-wide, machine-local friction directory before it lands, so a reflection outside the run can read them after `Worktree-Teardown` deletes the worktree.
A new `Close-Window` row between `Run-Shed` and `Land` detaches every terminal from the task worktree's reed session through a new `lym reed detach` verb.
The run's window therefore closes once the child's run is done, instead of standing through `Land`'s push wait and deploy.

## What changes

- **`internal/friction`:** the new `CopyNotes` copies every `*.md` note directly in a source directory into a destination its caller names.
  It skips the reflection report and the names the caller lists.
  It first removes leftover temp-named files in the destination.
  It then writes each note under a temp name ending in `.copying`, renames it into place and reports each renamed name to a callback.
  `IsCopyTempName` is exported so a later reader of the destination can skip partial copies.
  The function does file work alone and stays inside the package's closed import set.
- **`internal/lymdirs`:** `HubFrictionDirName`, `HubFrictionRunsDirName` and `HubFrictionLockName` name the hub friction directory under the Bolt checkout's `.lym`.
  They also name its `runs/<slug>/` subdirectories and the lock beside them.
- **`internal/battenshed`:** `Land.Call` first runs the friction hand-off, before the land lock, whether or not the child landed code.
  It runs only when the `FrictionHandOff.Enabled` seam says the reflection is on.
  It waits for the hub friction lock with the land lock's doubling poll and pause check, for at most ten minutes.
  The poll is now one `acquirePolled` helper shared by both locks, and the land lock's reasons are unchanged.
  A pause during the wait halts the row as the other waits do, and the resume runs the hand-off again.
  A per-row mark, `<row>-friction-handed`, lists every note name right after its rename and joins `runMarkerSuffixes`.
  A resume therefore copies only notes the mark lacks, and after a goto back to `Run-Shed` the re-run child's new notes are still handed on.
  A failed setting read, a wait given up and a failed copy only warn; the row is never Stuck for them.
- **`internal/battencli`:** `landDeps` wires the hand-off.
  `Enabled` reads the task worktree's `loom.friction.model`.
  `Copy` copies from `loomengine.LoomFrictionDir` into `runs/<slug>/` of the hub friction directory.
  `Lock` is a non-blocking write lock beside the runs directory.
  The land lock's acquire closure became the shared `tryWriteLock`.
- **`Close-Window` row:** it is a `Command` row in `contracts/recipes/batten-recipe.yaml` and `battenrecipe.NameCloseWindow`.
  It is gated by `batten.close_window` (default `true`) and runs `batten.close_window_command` (default `{lym} reed detach {task_dir}`).
  The command key is executable, so it is read from the template and the board default layer only, like the other command keys.
  Like the other Command rows it is Done whether its command succeeds or not.
- **Window reopen:** `windowClosed` reads `batten.close_window` and says a run's window is closed for good while the key is on and the current row is `Close-Window`, `Land` or `Worktree-Teardown`.
  It reads no history, so a goto back to `Run-Shed` or earlier opens the window again.
  `reopenWindow` opens no window for such a run.
- **`lym reed detach <worktree-dir>`:** `reedengine.Engine.DetachClients` lists the clients of the worktree's session and runs one `detach-client -s` over the session.
  It returns how many clients it detached.
  It takes no lock, ends no session, pane or server and types nothing into a pane.
  `detach-client` joins the probe's optional subcommands, so a multiplexer lacking it boots with a warning and the verb reports the failed call.
  The help states that the operator's own terminals and switched-in clients are detached too.
- **Rows past `Run-Shed`:** cancel's past-`Run-Shed` check and `pairteardown`'s started rows now include `Close-Window`.
- **Docs:** `internal/battenshed/doc.go`, `lym batten run`'s help and `docs/overview.md`'s batten section describe `Close-Window`, `Land`'s hand-off and why no `Close-IDE` row exists.
  `internal/termwindow`'s `OpenAttach` doc now states what the real-tmux test records: a client detached by `detach-client` exits 0.
  `PATTERN-lym-files` lists the hub friction directory among the `.lym` caches.
  `PATTERN-run-records` names `CopyNotes` as the one writer of note copies.

## Design decisions

- No `Close-IDE` row is added and the run place count is unchanged.
  Nothing closes a VS Code window from its command line: `code --help` offers `--new-window`, `--reuse-window` and `--wait` and no close option.
  `batten.open_ide` is off by default anyway.
- The hand-off copies and never moves, so the run's records archive keeps every note, and the halt-note read of that archive is unchanged.
- The hub friction directory is machine-local, since `Land` runs on the run's owner machine.
  A tracked directory would sync to every machine and let two machines file the same notes.
  A lost mark, which sits in `.lym`, can hand the same notes on twice.
- The hub friction lock stays in the callers, never in `internal/friction`, to keep that package's import set closed.
- The reopen logic and the new predicate moved from `internal/battencli/arm.go` to a new `window.go`.
  `arm.go` is on the file-length ratchet and may only shrink, so its entry is lowered to the new count.
- The hub friction directory's path is joined in `battencli` from `fabriclayout.HubScratchDir` and the `lymdirs` names, its one caller here.
- `PATTERN-run-records`' rule that no note is archived before a reflection covers it keeps its wording, since this change archives and deletes nothing.

## Tests

- `TestLand_HandsFrictionNotesOn` (battenshed) runs `Land` over a task worktree holding notes, the reflection report and an archive sibling with the real `CopyNotes`.
  It checks that only the live notes land, the worktree's notes stay and the hand-off runs before the land lock.
  It checks that a resume copies only notes the mark lacks and that the reflection off copies nothing.
  It checks that a failed copy and a lock held past the bound warn and leave the row Done, that the lock wait is bounded and doubles, and that a pause during it halts the row naming the goto.
- `TestCopyNotes_*` and `TestIsCopyTempName` (friction) cover the copy's filters, the leftover temp removal, an absent source and the temp-name test.
- `TestBattenPreRun_ReopensTheWindowWithNoClientAttached` gains rows: no reopen at `Close-Window` or past it with `batten.close_window` on, a reopen past it with the key off, and a reopen after a goto back to `Run-Shed` whose history holds `Close-Window`.
- `TestAttach_RealTmux` (reedengine, real tmux) now detaches its attached client.
  It checks that `DetachClients` reports one client, the attach exits 0, no client stays attached, the session and the agent's pane stand, and a second call detaches none.
- Recipe, coverage-guard, config-template, local-denied-key, overview-stage and started-row tests follow the new row and keys.

## Merge danger

**Door:** two-way
**Blast radius:** batten
