```yaml
lens: code-correctness
outcome: reported
```

The fork reviewer ran the code-correctness lens over the functions and branches the diff adds or changes.

**List: each function or branch, the case run, and the result**

- `Flow.RecordMovedHomes`, `ReadTilingOutput` fails: wrapped error, no lock taken. Correct.
- `RecordMovedHomes`, `lockPlacements` refused or timed out: error returned, nothing written. Correct.
- `RecordMovedHomes`, `Query` fails while the lock is held: the deferred release frees the lock, error returned. Correct.
- `RecordMovedHomes`, plan is empty: returns nil, nil and never writes the places file. Correct.
- `RecordMovedHomes` write closure, the first write fails to decode and is retried: `rehomed` is reset on each attempt, so nothing is counted twice. Correct.
- Write guard, `RecordOpen` (which runs outside the placement lock) gives the entry a new PID between plan and write: `entry.PID != m.pid` skips it. Correct.
- Write guard, entry is unsettled at write time (SettledBy 0): skipped. Correct.
- `planMovedHomes`, entry with `Home == ""`: `homeOf` is "", so the tiled desktop counts as different and the entry is rehomed with `OrderKey` = max+1 there. Correct as the change description states.
- `planMovedHomes`, `Home` names a desktop id that is gone but `HomeName` matches the window's desktop: `homeOf` resolves to that desktop and the entry is skipped. Correct.
- `planMovedHomes`, entry whose home was full, so the placement overflowed it into a free tile of a later desktop: home stays d2 and `LastDesktop` is d3. The read sees d3 ≠ home and tiled, and rehomes it to d3. **Wrong.** See F1.
- `planMovedHomes`, window that `Retile` seated off its home because the home was full (`reasonFull`, then `seatUntiled` into a later desktop's tile): rehomed on the next read. **Wrong.** Same cause, F1.
- `planMovedHomes`, `Clients` returns an error: logged at Debug, skipped. Correct.
- `planMovedHomes`, `Clients` returns no client: `sessionWindow` finds nothing, skipped. Correct.
- `planMovedHomes`, `Mode` returns an error: skipped silently. Correct as documented.
- `planMovedHomes`, window desktop id not in `snap.Desktops`: `to < 0`, skipped. Correct.
- `planMovedHomes`, window on all desktops, minimized, or on another output: skipped. Correct.
- `planMovedHomes`, two clients on one session. Client A is the entry's own Konsole (`entry.PID`), tiled on home B3. Client B is another terminal tiled on B4, and tmux lists B first. The read rehomes the entry to B4. The write guard passes, because it compares against the entry's PID, not the PID of the window found. Next retile, `planRetile` finds the entry's window by `windowIn(entry.PID, entry.Title)` and moves the untouched B3 window to B4. With A listed first, nothing happens. **Wrong**, and it depends on client order. See F2.
- `sessionWindow`, client whose nearest ancestor with windows has two windows: returns none and does not try later clients. Correct as documented.
- `sessionWindow`, client run under a non-Konsole app with one window (for example an editor's built-in terminal): that app's window is taken as the session's window. This is the same root cause as F2.
- `WindowHomeReader.Tick`, `now` is zero (the integration tests): 0 < interval, no read. Correct.
- `Tick`, first real tick: `last` is zero, so the read starts at once. Correct, and matches the change description.
- `Tick`, a read is still running: `reading` is set, no second read. Correct.
- `Tick`, memory visibility of `failures` between reads: read N stores `reading` false, the next `Tick` loads it, then starts read N+1. That chain orders the accesses. Correct.
- `Tick`, wall time steps backwards: `now.Sub(last)` is negative, so reads pause until `last` + interval. Acceptable.
- `WindowHomeReader.read`, dobby ctx cancelled mid-read on stop: `acquireWithin` or `Query` returns a ctx error, which `failures.Fail` logs as a failed read. **Misreported.** See F3.
- `recordMovedWindowHomes`, prime not in a KDE Wayland session: `retileFlow`'s `PreLaunch` error is logged once per episode. Correct.
- `recordMovedWindowHomes`, an entry's worktree was removed (entries are dropped only on placement reports): `sessionClientPIDs` → `NamedWorktree` error → Debug log, skipped. Correct.
- `primeTick`, the read's result: never joined into the tick's error, so a failed read never fails the dobby tick. Correct.
- Rehome order key, window dropped into tile 0 of a desktop ahead of windows already homed there: gets max+1 with no renumber by current tile order, unlike the placement's hand-move path (`updatePlaces` renumbers disturbed desktops). Retile order then disagrees with where the window stands. Minor. See F4.

**Findings**

- **F1 — BLOCKING, design.** `internal/kwinplace/homeread.go`, `planMovedHomes`. A window lym itself put off its home records that desktop as its new home within minutes. This covers a placement that overflowed past a full home, and a retile that seated a window off a full home. It breaks the invariant that an overflowed window takes no home: `Placement.Overflowed`, and the `!update.Overflowed` guard in `updatePlaces`. The read compares the window's desktop with its home only. The existing hand-move rule compares it with `entry.LastDesktop`, which a placement sets to where it put the window. Evidence:
  - `internal/kwinplace/homeread.go:109`: `desktop == snap.homeOf(entry)` is the only test.
  - `internal/kwinplace/planner.go:168` (`Overflowed: fromHome && i != start`).
  - `internal/kwinplace/places.go:280,298`: the overflow keeps its home, and a hand move is detected against `LastDesktop`.
  - `internal/kwinplace/retile.go:557`: `seatUntiled` uses a later desktop's tile.
  - Fix: count a window as moved only when its desktop also differs from `entry.LastDesktop`.
- **F2 — MEDIUM, design.** `internal/kwinplace/homeread.go`, `sessionWindow` and the write guard in `RecordMovedHomes`. The window found through the session's clients need not be the window the entry names, yet its desktop is written as that entry's home. With several clients, the first one listed decides. Retile, which finds the entry's window by PID and title, then moves a window the operator never moved. The write guard checks `entry.PID` against the PID read from the places file, not against the found window's PID. Evidence:
  - `internal/kwinplace/homeread.go:76` (`entry.PID != m.pid`), `:134-139` (the first client decides).
  - `internal/kwinplace/retile.go:579` (`windowIn(snap, entry.PID, entry.Title)`).
  - Fix: while the entry's own window (`entry.PID`) shows among the clients' windows, prefer it, or skip when the found window's PID differs from an open entry window.
- **F3 — LOW, design.** `internal/reedcli/homeread.go`, `read`. A dobby stop or re-exec that cancels ctx mid-read is logged as a warning that the read failed. It also opens a failure episode that a restarted dobby does not share. Evidence: `internal/reedcli/homeread.go:58-61`, where any error goes to `failures.Fail` and ctx cancellation is not checked.
- **F4 — LOW, design.** `internal/kwinplace/homeread.go`, `RecordMovedHomes`. A rehomed window always takes the last order key on its new desktop, whatever tile it stands in, and the desktop's keys are never renumbered. Retile's order then disagrees with the operator's arrangement, while a placement's hand-move path renumbers by current tile order. Evidence: `internal/kwinplace/homeread.go:79` (`rehome` only), `internal/kwinplace/places.go:318-325` (`updatePlaces` renumbers disturbed desktops).

Tool calls: none. Throwaway repositories created: none.
