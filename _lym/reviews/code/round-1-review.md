---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/kwinplace/homeread.go#planMovedHomes
    summary: A window lym itself put off its home records that desktop as its new home at the next read. This covers a placement that overflowed past a full home and a retile that seated a window off a full home. It breaks the rule that an overflowed window keeps its home.
    fix: "In planMovedHomes, after the `desktop == snap.homeOf(entry)` skip, add a skip for an entry that has a home among the desktops and whose window stands where lym last put or saw it, i.e. `if snap.homeOf(entry) != \"\" && desktop == entry.LastDesktop { continue }`. Every writer of LastDesktop records where lym put or saw the window: updatePlaces (Landed, and the hand-move rule), Settle (seenOn), recordRetiled, recordSeated, and RecordMovedHomes itself. So the existing hand-move case (window placed on B3, moved by hand to B4) still rehomes, and a homeless window still takes the tile it stands in, as the change description decides. In internal/kwinplace/homeread_test.go, add one row to TestFlow_RecordMovedHomes named for an overflowed window keeping its home: setup sets `entry.LastDesktop = \"d3\"`, wantHome d2, want nil. Unverified: that this row fails before the fix. By reading the code it should, since the current code rehomes any tiled window off its home."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/kwinplace/homeread.go#sessionWindow
    summary: The window found through the session's clients need not be the window the places entry names, and with several clients the first one listed decides. A second terminal attached to the session can rehome the entry, and retile, which finds the entry's window by PID and title, then moves a window the operator never moved. The write guard compares the entry's PID with itself, not with the found window.
    fix: "Give sessionWindow the entry's PID, as `sessionWindow(snap, clients, entry.PID, parentOf)`. Walk every client. When one client's single window has `PID == entry.PID`, return that window. Otherwise return the first client's single window, as now, so a session reattached from another terminal while the entry's window is closed keeps the documented behaviour. Update the call in planMovedHomes and sessionWindow's doc comment. Add a row to TestFlow_RecordMovedHomes with two clients: first a client under a second window of another process standing tiled on d1, then 950 under window 1 tiled on d3. Its h.parents maps the first client to that window's process, and it wants the entry homed on d3."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/reedcli/homeread.go#read
    summary: A dobby stop or re-exec that cancels ctx mid-read is logged as a warning that the read failed, and it opens a failure episode, though nothing failed.
    fix: "In WindowHomeReader.read, after `rehomed, err := recordMovedWindowHomes(ctx, r.prime)`, return without calling r.failures.Fail when `ctx.Err() != nil`, before the existing `if err != nil` branch."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/kwinplace/homeread.go#RecordMovedHomes
    summary: A rehomed window always takes the last order key on its new desktop, whatever tile it stands in, and the desktop's keys are never renumbered. A placement's hand-move path renumbers a disturbed desktop by current tile order, so the next machine start can seat the window in a different tile than the one the operator put it in.
    fix: "In RecordMovedHomes' writePlaces closure, after the loop, call `renumber(places, desktop, sitting)` for each desktop a window was rehomed onto. Build sitting from `CurrentOrder(snap.Tiles[desktop], windows sitting on desktop)`, mapped to worktrees: the rehomed worktrees by the window planMovedHomes found, carried as a new `window Window` field on movedHome, and the other settled entries homed there by `windowIn(snap, entry.PID, entry.Title)`, as reportUpdateFrom matches remembered windows. Keep only the worktrees whose entry is settled, not minimized and homed on that desktop. Extend the AWindowInATileOfAnotherDesktopIsHomedThere row's expected OrderKey to the tile-order position."
  - id: F5
    severity: LOW
    class: design
    origin: handler
    location: internal/kwinplace/homeread_test.go#TestFlow_RecordMovedHomes
    summary: No test reaches the write-time guard that leaves an entry alone once a newer window has taken it. RecordOpen writes the places file outside the placement lock, so that guard alone stops the read from rehoming a newer window's entry.
    fix: "Add one row to TestFlow_RecordMovedHomes whose clients stub first calls `RecordOpen(h.path, \"t1\", 77, \"T77!\", h.now)` and then returns `[]int{950}, nil`. Clients runs inside planMovedHomes, before the write. Want nil, and want the saved t1 entry to keep Home d2 with PID 77. The current `wantHome` check covers Home. Add a PID check for that row, or compare the whole saved entry against a literal."
  - id: F6
    severity: LOW
    class: design
    origin: handler
    location: internal/kwinplace/homeread.go#RecordMovedHomes
    summary: Every read takes the machine-wide placement lock and loads a KWin query script, even when no settled entry of the hub has a mode other than off. A hub with window placement off still queries KWin and contends for the lock every few minutes.
    fix: "At the top of RecordMovedHomes, before ReadTilingOutput and lockPlacements, read `ReadPlaces(PlacesPath(req.BoltDir))` and return nil, nil when no entry is Settled with a req.Mode answer other than off or an error. Keep the full checks under the lock as they are, since the file may change before the lock is taken."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:375
    summary: The package tree line for internal/kwinplace lists the plan, the flow and the retile, and leaves out the new timed read that homes a hand-moved window where it stands.
    fix: "Extend the internal/kwinplace line in docs/overview.md to end: `..., the retile that puts a hub's windows back in their places, and the timed read that homes a window moved by hand where it stands`."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The change description's `**Blast radius:**` reads `kwinplace`, but the diff also rewires the prime dobby's Tick and starts a goroutine from it. A panic or hang there takes down or stalls the prime dobby, not only window placement."
    fix: "In _lym/landing/summary.md's `## Merge danger` section, change the line to `**Blast radius:** dobby`."
---

## Findings

### [BLOCKING] A window lym moved off a full home is rehomed as if moved by hand
**Location:** internal/kwinplace/homeread.go#planMovedHomes
**Issue:** `planMovedHomes` tests only `desktop == snap.homeOf(entry)`.
`Plan` sets `Overflowed` when a window passes a full home into a later desktop's free tile (planner.go, `Overflowed: fromHome && i != start`).
`updatePlaces` then keeps the home and records the landed desktop as `LastDesktop` only.
`Retile` also seats a window whose home has no free tile into a later desktop's tile, and `recordSeated` records that desktop as `LastDesktop`.
In both cases the window stands tiled on a desktop other than its home, so the next read records lym's own overflow as the operator's new home.
The window then never returns home once the home frees.
The existing hand-move rule in `updatePlaces` compares a window's desktop with `entry.LastDesktop`, which this read ignores.

### [MEDIUM] The session's first client decides the home, not the entry's own window
**Location:** internal/kwinplace/homeread.go#sessionWindow
**Issue:** With lym's Konsole on home B3 and a second terminal attached to the same session tiled on B4, tmux's client order decides.
If the second terminal is listed first, the entry is rehomed to B4.
The write guard `entry.PID != m.pid` compares the entry with its own PID read moments earlier, never with the found window.
The next retile finds the entry's window by `windowIn(snap, entry.PID, entry.Title)` and moves the untouched B3 window to B4.

### [LOW] A cancelled read is logged as a failure
**Location:** internal/reedcli/homeread.go#read
**Issue:** The goroutine runs on the dobby loop's ctx.
A stop ends it inside `acquireWithin` or `Query`, and `read` passes that ctx error to `failures.Fail`, which warns that the windows were not read.

### [LOW] A rehomed window always takes the last order key
**Location:** internal/kwinplace/homeread.go#RecordMovedHomes
**Issue:** `rehome` sets `OrderKey` past every window homed there, and no `renumber` follows.
A placement's own hand-move path renumbers disturbed desktops by current tile order.
The read therefore records the desktop but not the tile position the operator chose, and a machine start seats windows by order key.

### [LOW] The write-time guard against a newer window has no test
**Location:** internal/kwinplace/homeread_test.go#TestFlow_RecordMovedHomes
**Issue:** `RecordOpen` writes outside the placement lock, so a window opened during a read is stopped only by the guard in the write closure.
No row reaches it: the placement-running row fails at plan time, not at write time.

### [LOW] The read queries KWin when nothing can be rehomed
**Location:** internal/kwinplace/homeread.go#RecordMovedHomes
**Issue:** Modes are asked last, after the placement lock and a KWin query.
On a hub whose every worktree is off, each read still loads a query script and holds the machine-wide lock that placements wait on.

### [LOW] The overview's kwinplace line omits the read
**Location:** docs/overview.md:375
**Issue:** The package map lists the package's parts and now misses one of them.

### [LOW] The blast radius names less than the diff can break
**Location:** _lym/landing/summary.md
**Issue:** `primeTick` replaces the prime dobby's Tick closure and starts the read's goroutine from it, so a defect there reaches the prime dobby itself.

## Rejected

- Code-scope lens: no findings to judge. Every change traces to a goal point or is forced by one.
- Considered, not raised: a missing `Root-Cause:` trailer. The board entry asks for a new behaviour, recording hand moves, that nothing did before, not a fix of a defect in existing code.
- Considered, not raised: the integration tests that call the prime Tick reach KWin. They pass `TickInput{}`, whose zero `Now` minus the zero `last` stays under the interval, so no read starts.
- Considered, not raised: a re-exec mid-read leaves the placement lock held. The lock is a file lock on a descriptor Go opens close-on-exec, so the exec releases it.
