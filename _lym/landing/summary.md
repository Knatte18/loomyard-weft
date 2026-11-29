# The machine start hand-off test drives the real placement child

The `internal/machinecli` start tests checked that a placed window is handed to the placement child
through a hand-written stand-in for `kwinplace.Spawn` and a hand-written opener that answered "placing" itself.
Both simulated repository modules, which `PATTERN-test-stand-ins` forbids.
In the hand-off test, the opener and the hand-off now run the real `kwinplace` code,
with stand-ins on that path for the desktop session's facts and the Konsole program.

## What changes

- `kwinplace` decides placement from a `Session` value: the environment and PATH lookups its checks read.
  `ThisSession()` is the calling process's session.
  `PreLaunch` and `OpenWindow` are now methods on it, and the callers in `machinecli` and `reedcli` go through `ThisSession()`.
  The checks themselves are unchanged.
- `termwindow.Konsole(program)` builds the Konsole launcher over a given path; `Resolve` uses it.
- New kit `internal/testkit/kdekit`, listed in `docs/overview.md`:
  - it holds a recording of a real Plasma 6 Wayland session's answers to the placement checks, with its source named in the file;
  - `Session` answers the checks from a recording, and `SessionOf` from a recording a test has cut.
  A tier0 test runs the checks over every recording, and a tier3 test compares the recording with a live desktop session.
- `TestStart_HandsEachPlacedWindowToThePlacementChild` moves from tier0 to tier1, into `start_integration_test.go`.
  It runs over a `hubforge` hub and a `lymbin`-built binary.
  Windows open through kwinplace's opener over the recorded session, with `true` standing in for Konsole.
  A wrapper records each hand-off and passes it to the real `kwinplace.Spawn`.
  The test checks that the prime's and a beam's windows are handed off with their titles and the pids they opened with,
  and that the real child settles each window's places entry with that title and pid.
  Before returning, it waits until no process works in the hub.
  A second row hands off with a missing binary, so `Spawn` itself fails:
  each hand-off becomes a warning, every worktree stays started, and no entry is written.
- `newStartDeps` loses its `handPlacement` stand-in.
  Its terminal never places, so no other start test reaches the hand-off.
  Its fixture can now take a real hub's path and prime name.
- `cmd/lym/tierpurity_test.go` allows the new test file to use `tmuxkit`'s process probes outside the tmux tier.

## Design decisions

- `kdekit` holds the session stand-in alone: the helper that opens a window over it lives in the test that uses it.
- The opener's "placing" answer comes from kwinplace's own checks over a recorded session, never from the test.
- The child inherits a PATH holding only `git`, so it never reaches the desktop of the machine running the test:
  its placement fails and it settles the entry, as the child does on a failed placement.
- The row that checked an unplaced window is not handed off is dropped.
  The remaining start tests open their windows unplaced and set no hand-off,
  so a hand-off there would call a nil function and fail the test.
- The test sets PATH and the run mark of the environment, so it does not run in parallel.
- The other `newStartDeps` stand-ins, for the hubs, the beam start child, the editor and the desktop, are left as they were.

## To check by hand

- The hand-off's pid is pinned per window, in `internal/machinecli/start_integration_test.go`:
  check that each hand-off's pid is compared with the pid that same window opened with, not only with being positive.
- The start test must not return before the placement child exits, in the same file:
  check that every path that starts or may start a child waits through `awaitNoProcessIn`.
  A `t.Fatalf` before that call skips the wait.
  The wait reads `/proc`, so on a system without it, it returns at once.
- `TestContract_RecordingMatchesTheLiveSession` in `internal/testkit/kdekit` is tier3:
  it needs a live Plasma 6 Wayland desktop and is run by hand.

## Merge danger

**Door:** two-way
**Blast radius:** kwinplace
