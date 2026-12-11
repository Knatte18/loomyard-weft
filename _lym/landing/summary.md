# Hand friction notes on at Land and close the window after Run-Shed

Batten's `Land` row now copies the task worktree's live friction notes into a hub-wide, machine-local friction directory.
The copies outlive `Worktree-Teardown`, which deletes the worktree, so a later reflection outside the run can read them.
No code in this change reads that directory yet.

A new `Close-Window` row between `Run-Shed` and `Land` detaches every terminal from the task worktree's reed session,
through a new `lym reed detach` verb.
The task window is therefore meant to close once the child's run is done, instead of standing through `Land`'s push wait
and deploy.

## What changes

- **`internal/friction`:** the new `CopyNotes` copies every `*.md` note directly in a source directory into a destination
  its caller names.
  It skips the reflection report and the names the caller lists, and first removes leftover temp-named files there.
  Each note is written under a temp name ending in `.copying`, renamed into place and reported to a callback.
  `IsCopyTempName` is exported so a reader of the destination can skip partial copies.
- **`internal/lymdirs`:** `HubFrictionDirName`, `HubFrictionRunsDirName` and `HubFrictionLockName` name the hub friction
  directory under the Bolt checkout's `.lym`, its `runs/<slug>/` subdirectories and the lock beside them.
- **`Land` hand-off:** it runs first in `Land.Call`, before the land lock, whether or not the child landed code,
  and only when the task worktree's `loom.friction.model` is set.
  It waits for the hub friction lock with the land lock's doubling poll and pause check, for at most ten minutes.
  Both locks now share one `acquirePolled` helper.
  A pause during the wait halts the row, and the resume runs the hand-off again.
  A per-row mark, `<row>-friction-handed`, records each note name right after its copy and joins `runMarkerSuffixes`.
  A resume or a goto back to `Run-Shed` therefore copies only notes the mark lacks.
  A failed setting read, a wait given up and a failed copy only warn.
- **`Close-Window` row:** a `Command` row gated by `batten.close_window` (default `true`),
  running `batten.close_window_command` (default `{lym} reed detach {task_dir}`).
  The command key is executable, so it is read from the template and the board default layer only.
  Like the other Command rows it is Done whether its command succeeds or not.
- **Window reopen:** while `batten.close_window` is on, a run at `Close-Window`, `Land` or `Worktree-Teardown`
  opens no window again.
  The check reads the current row, not the history, so a goto back to `Run-Shed` or earlier opens the window again.
  The close setting is read only after the client check,
  so a teardown resume whose task worktree is already gone does not fail on it.
- **`lym reed detach <worktree-dir>`:** `Engine.DetachClients` runs `detach-client -s` over the worktree's session
  and returns how many clients it detached.
  It takes no lock, ends no session, pane or server and types nothing into a pane.
  `detach-client` joins the probe's optional subcommands: a multiplexer lacking it boots with a warning,
  and the verb reports the failed call.
- **Rows past `Run-Shed`:** cancel's past-`Run-Shed` check and `pairteardown`'s started rows include `Close-Window`.
- **Docs and help:** `internal/battenshed/doc.go`, `lym batten run`'s help and `docs/overview.md` describe the new row,
  the hand-off and why no `Close-IDE` row exists.
  The help's paragraph on the Command rows no longer lists their command keys or default commands,
  and points to the `battenshed` package doc for their settings and window reopening.
  `PATTERN-lym-files` and `PATTERN-run-records` cover the hub copies.
  `OpenAttach`'s doc in `internal/termwindow` states which client exits are 0.

The rest is mechanical: the reopen logic moved from `battencli/arm.go`, which may only shrink, to `window.go`,
and the drift seams of `testkit/envkit` moved to `drift.go` to keep within the file length cap.

## Design decisions

- Every client viewing the task session is detached, including the operator's own terminals and a client switched in
  from another session, which loses its whole attach.
  The verb's help says so.
- No `Close-IDE` row is added and the run place count is unchanged.
  VS Code's command line offers no way to close a window, and `batten.open_ide` is off by default.
- The hand-off copies and never moves, so the run's records archive keeps every note.
- The hub friction directory is machine-local, since `Land` runs on the run's owner machine.
  A tracked directory would sync to every machine and let two machines file the same notes.
  A lost mark, which sits in `.lym`, can hand the same notes on twice.
- The hub friction lock stays in the callers, to keep `internal/friction`'s import set closed.

## Tests

- `TestLand_HandsFrictionNotesOn` (`battenshed`): only the live notes are copied, the originals stay,
  a resume copies only notes the mark lacks, and a failed copy warns and leaves the row Done.
- `TestBattenPreRun_ReopensTheWindowWithNoClientAttached` (`battencli`): when a resumed run opens its window again
  around `Close-Window`, with the setting on or off and after a goto back to `Run-Shed`.
- `TestAttach_RealTmux` (`reedengine`): a detach leaves the session and the agent's pane standing with no client
  attached, and the detached client exits 0.

## To check by hand

- Watch a real batten run on Linux: the task window should close at `Close-Window` and stay closed through `Land`.
  No test above checks that a desktop window closes.
- On native Windows, psmux's `detach-client` and the attach's exit status after it are unverified,
  so the window may stay open until teardown.
- Confirm that the help of `lym batten run` (`internal/battencli/cli.go`) does not omit why no `Close-IDE` row exists.

## Merge danger

**Door:** two-way
**Blast radius:** batten
