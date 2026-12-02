---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/kwinplace/planner.go#firstHubHome
    summary: firstHubHome treats the home of every places entry as a desktop the next mode has already counted to, though the prime's own entry, an entry placed under the same mode and an entry whose window has closed break that premise, so a window with an unknown parent can land on the orchestrator's desktop or an empty stale home with no step
    fix: "Narrow which entries firstHubHome counts, and pass what it needs from placeLocked. (1) Count only an entry whose window is open now on its home desktop alone: windowIn(snap, entry.PID, entry.Title) found and desktopOf(window) == snap.homeOf(entry), so the counted desktop is one hubWindowsOn also sees a hub window on. (2) Leave out the prime worktree's entry: add a field PrimeWorktree string to kwinplace.Request (internal/kwinplace/flow.go), set it in internal/reedcli/placewindowchild.go placementRequest from the primeName it already resolves through fabricengine.PrimeName, and have StandInAnchor take the names to skip (or a predicate) so firstHubHome skips that worktree. (3) Leave out an entry whose worktree's mode, read through req.ModeOf, is not beamsetting.WindowPlacementNext, since only a next-placed window's home lies one step past its parent; an entry whose ModeOf fails is skipped. Update the StandInAnchor doc comment and the internal/kwinplace/doc.go stand-in sentence to say which windows count. Add rows to TestStandInAnchor in internal/kwinplace/planner_test.go: an entry homed on d2 with no open window and a live one homed on d3 wants d3 counted; the prime's entry homed on d2 alone wants the current desktop, not counted. Unverified: that every existing caller of StandInAnchor outside flow.go and the tests is none (the affected-set lens found none), and that the flow harness's Request sets ModeOf for the recordings test; set it there if it does not."
  - id: F2
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/kwinplace/flow.go:323
    summary: for a window that has a home the plan log still reports anchor the current desktop with anchor_from the current desktop, though Plan starts at the home and never reads that anchor
    fix: "In placeLocked, when *needsAnchor is false, set anchorFrom to \"none, the window is not counted from its parent\" (or leave anchor \"\" so desktopLabel logs an empty anchor), so the log line at flow.go:353 names no anchor that did not decide the placement; the reason field already says the plan starts at the home."
---

### [MEDIUM] The hub's first home counts entries the next mode never counted to

**Location:** `internal/kwinplace/planner.go#firstHubHome`

**Issue:** `StandInAnchor` returns `firstHubHome`'s desktop with `Counted: true`, and `Plan` then takes no `next` step from it (`planner.go:90-91`, `planner.go:246`).
The premise is that every home in places lies one step past the parent, which holds only for windows the `next` mode placed.
`firstHubHome` (`planner.go:97-106`) scans every entry with no filter:
- The prime's own entry is homed on the desktop it was planned on with no step (`!in.Prime` at `planner.go:246`), so its home is the orchestrator's desktop.
  When a task's parent is another worktree whose place stays unknown, the prime's home can be the first one, and the task window lands beside the orchestrator under `next`.
- An entry placed under the `same` mode is homed on its parent's desktop, with the same effect.
- An entry whose window has closed keeps its home, since `updatePlaces` drops only entries of removed worktrees (`places.go:254`).
  Its home can be an empty desktop that `hubWindowsOn` (`planner.go:285-299`) never counts a hub window on.

The reported case, a parent with no entry and only `next`-placed homes, is fixed; these cases are not covered by any test row.

### [NIT] The plan log names an anchor that did not decide a homed window's place

**Location:** `internal/kwinplace/flow.go:323`

**Issue:** `placeLocked` defaults the anchor tuple to the current desktop and logs it at `flow.go:353-355` even when `needsAnchor` is false because the window has a home.
`Plan` starts at the home there (`planner.go:234-238`), so the logged `anchor_from` misleads a reader of the trace.

## Rejected

- Change description's blast radius `kwinplace` while the diff also moves the placement child's trace in `internal/reedcli`: the trace has no machine reader outside the updated test, and the record and config formats are unchanged, so the `two-way` door and the one-word radius hold.
