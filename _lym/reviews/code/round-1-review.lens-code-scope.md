```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to the goal points and the added entry that ask for it.

**Decisions** (the board entry's `## Change` bullets, its `## Operator decisions`, and the one `Added after Discussion` entry)
- C1: remember each worktree's desktop by a key that survives a reboot.
- C2: on `lym machine start`, create missing desktops and put every prime, beam and run window on its remembered desktop.
- C3: a run window always goes to its beam's run desktop, and a failed placement retries instead of staying on the active desktop.
- C4: only lym's own windows count toward a desktop's capacity.
- C5: a run desktop retiles whenever a lym window opens or closes on it, with the grid chosen from the window count.
- O1, O2 and O3 restate C1, C3 and C5.
- A1 (added entry): (1) only lym's own windows count; (2) the grid fits the window count; (3) the 5×2 caps go, and a desktop is full when one more window would need a tile below `min_tile_*`; (4) a full run desktop sends the next window on to the next desktop.

**Changes and what they trace to**
- `places.go` `HomeName`/`HomeNumber`, `homeIn`, `setHome`, the write-back in `updatePlaces`, `rehome`; `snapshot.go` `homeOf`; the `homeOf` call sites in `planner.go`, `flow.go` and `retile.go`; `recordRetiled` setting the home → C1.
- `desktops.js`, `DesktopsScript`, `Runner.CreateDesktops`, `NewDesktop`, `wantsNewHome`, `missingDesktops`, `Placement.Create`, the create-and-replan in `placeLocked` → C2. It also covers the `next`-from-last case of C3/A1(4).
- `transientError`, the attempt loop in `Place`, and `parentDeadline` moved onto `flowRun` → C3 (retry).
- `StandInAnchor` and the `placeLocked` anchor switch → C3, through the parent-wait fallback the board entry lists as a cause.
- `hubWindowsOn`; `hubWindowIDs`, `otherWindows` and the `hub` argument threaded through `planRetile`, `gridOrder` and `putBack` → C4, A1(1).
- Removing `maxGridCols`/`maxGridRows`, the new `Capacity` and `GridFor` → A1(2) and A1(3).
- `watch.go` (`RegridAfterClose`, `Regrid`), `SpawnWatch`, `WatchVerbName`/`WatchPrimeFlag`, `RoleWindowWatch`, `Request.WhenPlaced`, `Flow.isAlive`, `watchwindowchild.go`, the `placewindowchild.go` `watchPlacedWindow`, and the cli.go pre-run skip and `AddCommand` → C5 (close).
- `lockPlacements`/`queryTiling` extracted in `retile.go`, and `retileFlow` split out in `reedcli/retile.go` → forced by C5, because `Regrid` reuses them.
- Docs: `kwinplace/doc.go`, `reedcli/doc.go`, the retile `Long` text, `docs/overview.md`, `pattern/PATTERN-daemon-wakeups.md`, `cmd/lym/daemonwakeups_test.go` → forced by the traced changes.
- Test hunks → forced by the traced changes.
- No change traces to no decision, so there is no unrequested scope.

**Decisions and the changes that build them**
- C1: built.
- C2: built through the placement child, which every start window passes through. A1(4) overflow past the last desktop is not built (finding 1).
- C3: partly built. Some listed causes are left unaddressed (findings 1 and 2).
- C4 / A1(1): built as "this hub's windows" rather than "lym's own windows" (finding 3).
- A1(2) and A1(3): built.
- C5: built for open (the planner grids the target) and for close (the watch).

**Findings**

1. **MEDIUM, scope.** `internal/kwinplace/planner.go:183-203`. When the run desktop is the last one and full, the window is left where it opened instead of going on to a next desktop or retrying. This misses C3 ("a failed placement retries instead of staying on the active desktop") and A1(4). The board entry names "every desktop counts as full" as a cause of runs landing on B2.
   - Evidence: `planner.go:203` returns `Warning "every desktop from %s is full"` with no `Create`. Desktops are created only for `start == len(desktops)` (`planner.go:178-180`) and for a home past the last desktop (`planner.go:165-167`). `flow.go:333-334` returns a non-transient error, so there is no retry. `flow_test.go:459-477` `NoRoomAnywhereReleasesTheLock` pins the window being left in place.
   - On a 1920x1080 screen, `Capacity` still gives 1×3, so a fourth run window with no desktop past B3 stays on the active desktop.

2. **MEDIUM, scope.** `internal/reedcli/placewindowchild.go:94-96,116`; `internal/kwinplace/flow.go:182`. The board entry lists `desktop.window_command`, which runs after placement, as a cause that "can snap the window into the active desktop's grid". C3 asks that a run window always reach its beam's run desktop. The diff leaves the command untouched; the summary's design decision says so, but nothing in the decision record licenses leaving it.
   - Evidence: `flow.go:182` still runs `afterPlace` after placement. `desktophook/window.go:79-88` runs `cfg.WindowCommand` unchanged. The summary's "Design decisions" bullet on `desktop.window_command` admits it is left as it is.

3. **MEDIUM, scope.** `internal/kwinplace/planner.go:206-223`, `internal/kwinplace/retile.go:273-282`. C4 and A1(1) say "lym's own windows". The diff counts only windows that this hub's places file names, so another hub's lym windows are treated as foreign.
   - `apply.js` `buildGrid` unmanages every window on the target desktop and then manages only `input.zones`. A placement or regrid from one hub therefore untiles every other hub's windows on a shared desktop.
   - The board entry's own cause text lists "other hubs included" among the windows wrongly counted, which leaves the intent ambiguous. That ambiguity calls for a ruling, not a silent narrowing.
   - Evidence: `hubWindowsOn` matches only `in.Places` (`planner.go:215-218`), and `hubWindowIDs` (`retile.go:274-282`) matches only `places`. `apply.js` `buildGrid` runs `tile.unmanage(w)` over every tile. The summary says "Other hubs' windows count as foreign".

Tool calls: none. The inherited context held the decision record, the summary, every diff piece and the code cited.
