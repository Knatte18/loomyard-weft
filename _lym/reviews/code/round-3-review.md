---
verdict: APPROVED
findings:
  - id: F1
    carries: F1
    severity: MEDIUM
    class: decision
    location: internal/kwinplace/planner.go#hubWindowsOn
    summary: Only windows of this hub's places entries count, and apply.js unmanages every window on the target desktop before it tiles the told zones, so a placement or regrid by one hub untiles another hub's lym windows on a shared desktop, while the entry asks to count lym's own windows
    fix: "Leave the code as it is and defer to the run's parent, who rules between two choices. (a) Count every hub's windows on this machine as lym's own: `hubWindowsOn` in planner.go and `hubWindowIDs` in retile.go also match the entries of the other hubs' places files, read through the machine's hub registry; that reader does not exist in kwinplace today, unverified which registry call lists the hubs' Bolt dirs. (b) Accept the per-hub reading, and record that another hub's windows on a shared desktop lose their zones when this hub places or regrids there. The decision record takes no new entry once Code-Review has begun, so the parent files a ruling for (a) as a board note for a new task."
prior:
  - id: F1
    status: open
    answer: Held by the parent, and the decision record lists no added entry that settles it, so it is carried.
  - id: F2
    status: resolved
    answer: "Flow.Place (internal/kwinplace/flow.go:196-199) returns the warning alone once run.applied is set, so a window moved into a grid gets no afterPlace call; mode off and a window that never shows still reach afterPlace, and req.WhenPlaced still runs for a recorded placement. Gating on applied rather than placedOn is sound: a record that fails after a successful apply leaves the window in the grid, and the command would move it. Place's doc, doc.go, template.yaml, desktophook's package doc, machinecli's doc, reedcli's place-window and window docs and docs/overview.md now say the command runs only for a window not moved into a grid. TestFlow_Place pins no call for a placed window (PlacesAndRecordsRunningNoCommand, AFailedRecordRunsNoCommandForAWindowMovedIntoTheGrid, WhenPlacedRunsForAPlacedWindowOnly) and one call for unplaced windows (AWindowThatNeverAppears, OffRecordsTheLockedSnapshot, AFailedApply). The kwinplace tier-0 tests pass."
---

### [MEDIUM] Another hub's lym windows lose their zones on a shared desktop

**Location:** `internal/kwinplace/planner.go#hubWindowsOn`

**Issue:** Carried from round 2 and still held by the run's parent.
A placement or regrid counts and tiles only the windows of its own hub's places entries.
`apply.js` unmanages every window on the target desktop before it tiles the told zones,
so another hub's lym windows on that desktop lose their zones.
The board entry asks to count lym's own windows.
No added entry in the decision record settles which reading holds.

## Focus review

- Focus 1: `Flow.Place` skips `f.afterPlace` for a window it applied into a grid (`run.applied`), and still calls it for a window left where it opened and for mode `off`.
  `req.WhenPlaced` runs for a recorded placement before that return.
  A failed apply counts as no move and gets the command, as Place's doc states.
  Verdict: the behaviour the focus asks for holds.
- Focus 2: Place's doc comment, the package doc in `internal/kwinplace/doc.go`, the `window_command` and `window_wait_ms` comments in `internal/desktophook/template.yaml`, and the other docs the fix touched all state the code's rule:
  under placement the command runs only for a window not moved into a grid, and never after SIGTERM.
  `internal/ideengine/spawn.go` still says it runs the window command, which holds, since `lym ide` does not go through the placement child.
  Verdict: no defect.
- Focus 3: `wantEnded` now takes the expected after-place count.
  `PlacesAndRecordsRunningNoCommand` expects events `query, query, apply` with no call.
  `AWindowThatNeverAppears`, `AFailedApply` and `OffRecordsTheLockedSnapshot` each assert one call for an unplaced window.
  Verdict: no defect.

## Rejected

- `Flow.Place` returns at the `ctx.Err()` check before it calls `req.WhenPlaced`, so a SIGTERM that lands between the record and that check starts no watch, and neither Place's doc nor `Request.WhenPlaced`'s doc says so.
  The window is only as long as the record's return.
  An incremental round raises a new finding at BLOCKING alone, and this gap is not one.
