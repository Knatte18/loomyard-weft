# The machine start hand-off test drives the real placement child

The `internal/machinecli` start tests checked that a placed window is handed to the placement child
through a hand-written stand-in for `kwinplace.Spawn` and a hand-written opener that answered "placing" itself.
Both simulated repository modules, which `PATTERN-test-stand-ins` forbids.
The hand-off test now drives the real modules,
and only what lies outside the repository is stood in for: the desktop session's facts and the Konsole program.

## What changes

- `kwinplace` decides placement from a `Session` value: the environment and PATH lookups its checks read.
  `ThisSession()` is the calling process's session.
  `PreLaunch` and `OpenWindow` are now methods on it, and the callers in `machinecli` and `reedcli` go through `ThisSession()`.
  Behaviour in production is unchanged.
- `termwindow.Konsole(program)` builds the Konsole launcher over a given path; `Resolve` uses it.
- New kit `internal/testkit/kdekit`:
  - it holds a recording of a real Plasma 6 Wayland session's answers to the placement checks, with its source named in the file;
  - `Session` answers the checks from a recording;
  - `Opener` opens a window through kwinplace's real opener over that session, with a program the test names in place of Konsole.
  A tier0 test runs the checks over every recording, and a tier3 test compares the recording with a live desktop session.
- `TestStart_HandsEachPlacedWindowToThePlacementChild` moves from tier0 to tier1, into `start_integration_test.go`.
  It runs over a `hubforge` hub and a `lymbin`-built binary.
  Windows open through `kdekit.Opener`, with `true` standing in for Konsole.
  A wrapper records each hand-off and passes it to the real `kwinplace.Spawn`.
  The test checks that the prime's and a beam's windows are handed off with their titles and pids,
  and that the real child settles each window's places entry with that title and pid.
  A second row hands off with a missing binary, so `Spawn` itself fails:
  each hand-off becomes a warning, every worktree stays started, and no entry is written.
- `newStartDeps` loses its `handPlacement` stand-in.
  Its terminal never places, so no other start test reaches the hand-off.
  Its fixture can now take a real hub's path and prime name.

## Design decisions

- The opener's "placing" answer comes from kwinplace's own checks over a recorded session, never from the test.
  So the test fails if those checks change.
  The child inherits a PATH holding only `git`, so it never reaches the desktop of the machine running the test:
  its placement fails at the screen read, and it settles the entry, as the child does on any failed placement.
- The row that checked an unplaced window is not handed off is dropped.
  The remaining start tests open their windows unplaced and set no hand-off,
  so a hand-off there would panic on a nil field and fail.
- The test sets PATH and the run mark of the environment, so it does not run in parallel.
- The other `newStartDeps` stand-ins, for the hubs, the beam start child, the editor and the desktop, are left as they were.
  The stand-in inventory lists them for their own sweep.

## Merge danger

**Door:** two-way
**Blast radius:** kwinplace
