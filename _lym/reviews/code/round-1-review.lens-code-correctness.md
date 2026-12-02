```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on a concrete input.

**Per function or branch: the case I ran, and whether it is correct**

- **`StandInAnchor`, parent with no entry and one Konsole window carrying the title** (`TheParentsTitledWindowWithNoEntry`): returns d3, not counted, from "the parent's window, found by its title". Correct.
- **`StandInAnchor`, parent with no entry, its window retitled, hub entries homed on B3** (the Neve recording): returns B3, counted, from "the first desktop that is home to a window of the hub". Correct.
- **`StandInAnchor`, parent has an entry and its window is shown**: returns that window's desktop, not counted. Same as before the diff. Correct.
- **`StandInAnchor`, parent has an entry, its window is not shown, it has a home**: returns the home, not counted, so `next` still steps. Same as before. Correct.
- **`StandInAnchor`, parent has an entry with no window and no home, places empty apart from the parent**: `firstHubHome` returns "", so the current desktop is returned, not counted. Same as before. Correct.
- **`StandInAnchor`, parent unknown, places hold the prime's own entry homed on the orch desktop B2, and a task homed on B3**: returns B2, counted. `Plan` under `next` takes no step, finds room on B2 (only the orch window counts there) and places the task window on the orchestrator's desktop. **Wrong**, see finding 1.
- **`firstHubHome`, `places` nil or empty**: the inner loop runs zero times and returns "". Correct.
- **`firstHubHome`, every desktop of the snapshot holds a home**: returns the lowest by Order. Map iteration order does not matter because the outer loop is ordered. Correct.
- **`firstHubHome`, an entry whose window has closed, its home resolved through `HomeName` or `HomeNumber`**: returns that desktop even though no hub window sits on it now. **Inconsistent** with `hubWindowsOn`, which counts only live matching windows. See finding 1.
- **`Plan`, `fromHome` true**: reason is "starts at its home X". No step, and `Overflowed` is computed as before. Correct.
- **`Plan`, anchor not among the desktops** (`Anchor` = "gone"): falls back to the current desktop, with the same index as the old `max(0, indexOf(current))`. `next` then steps as before. Correct.
- **`Plan`, anchor not among the desktops and current desktop "" (empty snapshot field)**: `max(0, -1)` gives 0, then `next` steps to 1, identical to the old code. The reason reads "starts after the anchor ," with an empty label; that is cosmetic. Correct.
- **`Plan`, `AnchorCounted` true and mode `same`**: no step, as before, since only `next` ever stepped. Correct.
- **`Plan`, `AnchorCounted` true and `Prime` true**: unreachable, because `needsAnchor` is false for a prime and so `counted` stays false. Correct.
- **`Plan`, the counted start desktop full (B3 with six hub windows, capacity 4)**: passes B3 and appends "passed B3, full at 6…"; B4 has room and becomes the target with `Homeless` true. Matches `TestRecordings_PlanPassesADesktopOverCapacity`. Correct.
- **`Plan`, every desktop from the start on full**: returns `Create` with the reason "no desktop from there on has room". Correct.
- **`Plan`, `wantsNewHome` branch**: returns `Create` and a reason; the code path is unchanged. Correct.
- **`Plan`, the window is not in KWin's report, or the output is missing**: `Warning` is set and `Reason` is ""; the log line then shows target "" and reason "". No panic. Correct.
- **`placeLocked`, mode `off`**: returns before the new log line, as before. Correct.
- **`placeLocked`, `needsAnchor` false** (a homed task window, or the prime): the log reports anchor = the current desktop and `anchor_from` = "the current desktop". For a homed window, `Plan` ignores the anchor and starts at the home, so that field is misleading. The reason field does say "starts at its home". **NIT**, see finding 2.
- **`placeLocked`, parent known and its desktop present**: anchor is the parent's place, `counted` false. Correct.
- **`placeLocked`, parent unknown and the deadline not passed**: returns true (wait) before planning, so nothing is logged. Correct.
- **`placeLocked`, parent known but its `LastDesktop` gone, or the deadline passed**: takes the `default` branch through `StandInAnchor`, and `counted` is passed through. `fallback` is true, so the window stays homeless as before. Correct.
- **`placeLocked`, re-entry after `CreateDesktops`**: `counted` is recomputed from a fresh snapshot, and the plan is logged twice, once per pass. Correct.
- **`desktopLabel`, given "" or an unknown id**: returns the input. Given a desktop with an empty `Name`: returns the id. Correct.
- **`placeHandedWindow`, the worktree does not resolve**: the sink is set to the hub's logs before the warning is logged. Correct.
- **`placeHandedWindow`, the worktree resolves but `placementRequest` or `NewRunner` fails**: the sink is the worktree's `.lym/logs`, so the warning lands there. `TestPlaceWindowChild` now reads that directory. Correct.
- **`placeHandedWindow`, a record logged before the sink is set** (inside `lymcwd.NamedWorktree`): no trace is lost. Before an override the default sink resolves from the child's working directory, which `Spawn` sets to `hubPath`. `SetDurableSinkDir` then resets the sink generation. Correct.

**Findings**

1. **MEDIUM, design, `internal/kwinplace/planner.go:97-106` (`firstHubHome`)**
   - Summary: `firstHubHome` takes the home of every entry in places as a desktop the mode "has already counted to", and `Counted: true` suppresses the `next` step. Two kinds of entry break that premise:
     - the prime's own entry, homed on the orchestrator's desktop, because a prime is planned with no step;
     - an entry from a window placed under `same` mode.
   - Effect: a window whose parent stays unknown can land on the orchestrator's desktop under `next`.
   - It also counts homes of entries with no open window, so the anchor can be a desktop no hub window sits on now. That disagrees with `hubWindowsOn`, which counts only live matching windows.
   - Evidence:
     - `planner.go:90-91` and `planner.go:98-102` have no filter on prime, mode or live window.
     - In `planner.go:246`, `!in.Prime` means a prime window takes no step, so its home is its anchor desktop.
     - `planner.go:285-299` (`hubWindowsOn`) counts only live matching windows.
     - `places.go:254` drops entries only for removed worktrees, so homes of closed windows of living worktrees and the prime's entry stay.
     - `planner_test.go` has no row with a prime-homed or `same`-homed entry.

2. **NIT, consistency, `internal/kwinplace/flow.go:323` and `flow.go:353-355`**
   - Summary: when `needsAnchor` is false because the window has a home, the plan log still reports `anchor` = the current desktop with `anchor_from` = "the current desktop". `Plan` never uses that anchor for a homed window, so the log names an anchor that did not decide the placement.
   - Evidence: `flow.go:323` sets the default tuple; `planner.go:234-238` starts at the home and ignores `in.Anchor`.

**Tool calls**
- The `orderedDesktops`/`wantsNewHome` definitions in `snapshot.go` and `reportUpdateFrom` in `flow.go`: my context lacked the snapshot helpers `firstHubHome` relies on and how a fallback placement is recorded.

I created no throwaway repositories.
