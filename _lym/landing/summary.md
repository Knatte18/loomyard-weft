# Record a window moved by hand to another desktop's tile as its new home

A window's home desktop was recorded only when a window was placed, and nothing watched a window once its placement ended.
When the operator moved a beam's window from its home desktop to another and restarted the hub,
the window opened on its old home again.
Its task windows, which count from their parent orch's window, followed it there.

The prime's dobby now reads every few minutes where the hub's terminal windows stand.
A window that stands in a tile of a desktop other than its home is recorded as homed there,
so the next machine start or retile puts it back where the operator left it.

## What changed

- `kwinplace.Flow.RecordMovedHomes` takes the placement lock, queries KWin and plans from the snapshot and the places file.
  It then rehomes each moved window in one locked write of the places file, in the same way a placement does.
  It records the desktop's id, name and position, orders the window after the windows already homed there, and sets its last desktop and output.
  It moves no window.
- A window is found through its worktree's tmux session: the nearest process up a terminal client's ancestor chain that KWin shows a window for.
  It is never matched by title.
- A window keeps its home while its placement runs, while it is minimized, and while its worktree's placement mode is off or does not read.
  It also keeps it when it sits on several desktops or on all, on a screen other than the tiling one, or in no tile.
  An entry that took a newer window between the read and the write is left alone.
- `reedcli.WindowHomeReader` starts a read at most every three minutes, on a goroutine of its own and never two at once,
  so a slow KWin or a held lock never holds up a dobby tick.
  It reads the same desktop config and per-worktree modes `lym reed retile` reads.
  A failed read, including a dobby that runs outside a KDE Plasma Wayland session, is logged once per episode.
- The prime dobby's `Tick` closure moved out of `internal/beamcli/dobbydeps.go` into `primeTick` in `dobbyprime.go`, which also starts the read.
  `dobbydeps.go` is at its file-length ratchet, so its entry drops to the new count.
- The package docs of `kwinplace`, `reedcli` and `beamcli` and the `retile` help text describe the read.

## Design decisions

- The read runs on a timer only, with no hook before a hibernate or a stop.
  The operator hibernates the machine itself, and a hibernate keeps the windows where they stand.
- "On no desktop's tile" is read as: a window must sit in a tile of the one desktop it is on, on the tiling screen, to be rehomed.
  An untiled window on another desktop keeps its home, and a retile takes it back there.
  A placement's own report still rehomes a hand-moved window as before, tiled or not.
- A window with no home that sits in a tile is recorded as homed there.
  Such a window was left where it opened for want of its parent orch's window, and a tile it now stands in is where the operator keeps it.
- When a client's process shows more than one window, the read cannot tell which one shows the session, so that window keeps its home.
  lym opens each Konsole window with `--separate`, so this happens only for a terminal the operator opened by other means.
- The window found need not be the process the places entry names.
  A session the operator reattached from another terminal is homed where that terminal stands.
- The first read starts at the dobby's first tick.
  A window whose placement has not finished by then keeps its home until a later read.
- A tick with a zero time starts no read, so the dobby wiring's integration tests never reach KWin.

## Tests

`TestFlow_RecordMovedHomes` in `internal/kwinplace/homeread_test.go` drives the read over hand-built snapshots.
It checks that a moved, tiled window is rehomed with its id, name, position, order key, last desktop and output.
It also checks that a window without a home takes its tile's desktop, and that no apply runs.
Each case that keeps the home has its own row: in a tile of its home, untiled, on every desktop, minimized, on another screen,
placement running, mode off, mode unreadable, no client, clients not listed, and a client process showing several windows.

## Merge danger

**Door:** two-way
**Blast radius:** kwinplace
