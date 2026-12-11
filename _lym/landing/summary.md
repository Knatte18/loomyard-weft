# Record a window moved by hand as homed on its new desktop

A window the operator dragged to another desktop was recorded as homed there only once another window was placed.
Without such a placement it could open on its old desktop at the next `lym machine start`,
and a window with no home of its own, placed from its parent orch's desktop, followed it there.

The prime's dobby now reads, at most every three minutes, where the hub's placed windows stand.
A window moved into a tile of another desktop than its home is recorded as homed there,
so the next machine start or retile puts it back where the operator left it.
The read moves no window.

## Design decisions

- **Timer only.** Nothing reads the windows before a hibernate or a stop.
  A move made after the last read and before a restart is not recorded by it.
- **Off the tick.** `reedcli.WindowHomeReader` runs each read on its own goroutine, never two at once,
  so a slow KWin does not hold up the dobby. A failing read is logged once per episode.
- **One lock.** `kwinplace.Flow.RecordMovedHomes` holds the placement lock across its KWin query and its write.
  It leaves alone an entry that has taken a newer window since the query.
  It takes no lock and queries nothing when no placed window's worktree has a mode that places.
- **Finding the window.** It is found through the process trees of the session's tmux clients, never by title alone.
  While the window the places entry names is open, no other window is taken for it.
- **What keeps its home:** a window whose placement is running, one that is minimized, on several or all desktops,
  on another screen or in no tile, and one whose worktree's mode is off or unreadable.
- **Overflow is not a move.** A window standing where it was last placed or seen keeps its home,
  so one put past a full home still returns to it.
  A window seen back on its home, tiled or not, is recorded as last seen there.
- **Order.** The windows on a desktop that gained one are reordered as they stand there.

The prime dobby's `Tick` closure moves from `dobbydeps.go` to `primeTick` in `dobbyprime.go`,
and the `retile` help text now says that a tiled hand move is picked up within a few minutes.

## To check by hand

- Not run on a live KDE Plasma desktop; the tests use hand-built snapshots.
  Drag a placed window into a tile of another desktop, wait a few minutes, then restart or retile and see where it lands.
- `internal/kwinplace/homeread.go`, `sessionWindow`: once the window the entry names is closed,
  the first tmux client whose process chain reaches a window decides the home.
  With several terminals attached to the session, tmux's client order picks which desktop is recorded.
- No test covers `reedcli.WindowHomeReader` (its interval, its single running read, the cancelled read)
  or the early return of `RecordMovedHomes` when no window can move.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
