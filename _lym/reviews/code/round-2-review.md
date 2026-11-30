---
verdict: APPROVED
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: decision
    location: internal/kwinplace/planner.go#hubWindowsOn
    summary: Only windows of this hub's places entries count, and apply.js unmanages every window on the target desktop before it tiles the told zones, so a placement or regrid by one hub untiles another hub's lym windows on a shared desktop, while the entry asks to count lym's own windows
    fix: "Leave the code as it is and defer to the run's parent, who rules between two choices. (a) Count every hub's windows on this machine as lym's own: `hubWindowsOn` in planner.go and `hubWindowIDs` in retile.go also match the entries of the other hubs' places files, read through the machine's hub registry; that reader does not exist in kwinplace today, unverified which registry call lists the hubs' Bolt dirs. (b) Accept the per-hub reading, and record that another hub's windows on a shared desktop lose their zones when this hub places or regrids there. The decision record takes no new entry once Code-Review has begun, so the parent files a ruling for (a) as a board note for a new task."
  - id: F2
    carries: F8
    severity: MEDIUM
    class: design
    location: internal/kwinplace/flow.go#Place
    summary: Flow.Place still calls afterPlace, which runs desktop.window_command, after every window it put in a grid; the board entry names that command as a cause that snaps a run window into the active desktop's grid, and the parent ruled the fix in scope
    fix: "In `Flow.Place` (internal/kwinplace/flow.go), skip `f.afterPlace` when `run.placedOn != \"\"`: return `warning` alone there, after `req.WhenPlaced` runs, and keep calling `f.afterPlace` for a window left where it opened and for mode off. Update Place's doc comment (it says it then calls afterPlace), the package doc line `All but a cancel run the caller's command afterwards` in internal/kwinplace/doc.go:50, and the `window_command` and `window_wait_ms` comments in internal/desktophook/template.yaml to say that under placement the command runs only for a window the placement left where it opened. Update the TestFlow_Place assertions that pin an after-place call for a placed window: `wantEnded` (flow_test.go:273) expects one after-place call whenever applies > 0, the events lists at flow_test.go:352 and :954 end in \"after\", and flow_test.go:540 expects one after-place call; each should expect none for a placed window, and one row should keep asserting that an unplaced window (mode off, or one that never appears) still gets the command."
prior:
  - id: F1
    status: resolved
    answer: Plan now ends in a Create for the desktop after the last one, and placeLocked creates and replans under the same lock hold; the created guard is reset per attempt, so a later attempt finds the created desktop instead of creating again. NextFromTheLastDesktopCreatesTheRunDesktop asserts one lock acquire, and NoRoomAnywhereCreatesADesktopAndReleasesTheLock asserts the window lands on new3.
  - id: F2
    status: open
    answer: No added entry settles it; carried as F1.
  - id: F3
    status: resolved
    answer: worthRetrying counts errScriptLockBusy from any script run; rows cover the busy lock at the awaited query, the locked query and the apply.
  - id: F4
    status: resolved
    answer: The door is one-way; internal/state/doc.go documents that unknown keys survive a rewrite, so the summary's prose is grounded.
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: open
    answer: Place still runs afterPlace for a placed window; carried as F2 with class design.
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
  - id: F17
    status: resolved
  - id: F18
    status: resolved
  - id: F19
    status: resolved
  - id: F20
    status: resolved
  - id: F21
    status: resolved
---

### [MEDIUM] Another hub's lym windows lose their zones on a shared desktop

**Location:** internal/kwinplace/planner.go#hubWindowsOn

**Issue:** Carried from round 1's F2, held by the parent.
No added entry in the decision record settles it, so it stays open for the parent's ruling.

### [MEDIUM] The window command still runs after a window the placement put in a grid

**Location:** internal/kwinplace/flow.go#Place

**Issue:** Carried from round 1's F8, which the parent ruled in scope.
`Place` calls `req.WhenPlaced` and then `f.afterPlace` for every placement that did not end through ctx, including one that put the window in its run desktop's grid.
`afterPlace` is `desktophook.AfterPlacement`, which runs `desktop.window_command`;
the template describes that command as a tiling script that snaps the new window into the active desktop's grid, the cause the board entry lists for run windows leaving their run desktop.
The fixer left no disposition, and the code is unchanged on this point.

## Focus verdicts

- `Plan` and `placeLocked` with every desktop full: `Plan` returns `Create` for position `len(desktops)`, and `placeLocked` creates it and replans by recursion while the caller still holds the placement lock, which `placeWindow` releases once the recursion returns.
  `run.created` stops a second create within one attempt; a later attempt resets it, and its fresh query shows the created desktop empty, so the plan targets it rather than creating again.
  Not a defect.
- Busy locks: `worthRetrying` covers `errScriptLockBusy` from `Query`, `Apply` and `CreateDesktops` (all through `lockScripts`), and `takeLock` and `lockPlacements` wrap a busy placement lock as `transientError`.
  Both loops stop at `placeAttempts`.
  The busy-script rows, `ALockHeldPastTheBudget` and `AHeldPlacementLockIsTriedAgain` each fail if their retry is lost.
  Not a defect.
- Watch survival: `SpawnWatch` waits on an intermediate that starts the watch detached in its own session and exits, so the watch is out of the placement child's tree and group before the window command runs.
  No production code sets a child subreaper.
  `subjectPassSpared` holds `RoleWindowWatch`, and `TestEndSubject_EndsTheRunsThenTheSubjectAndItsDobbyLast` gains a window-watch record left alone on the hub owner's pass.
  `TestWindowWatch` holds the registration, argv and reparenting; `TestWatchWindowVerb_LogsAHubThatCannotBeRetiled` holds the verb's wiring.
  Not a defect.
- `RegridAfterClose`: it regrids the entry's `LastDesktop` while the entry still names the closed pid, else the desktop the window was placed on; a busy lock is retried as above.
  Not a defect.

`lym gate test ./internal/kwinplace ./internal/runproc` passed: 232 passed, 0 failed, 3 skipped.
