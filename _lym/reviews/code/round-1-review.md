---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/kwinplace/arm.js:75
    summary: a new Konsole window KWin activates before it emits windowAdded becomes the focus holder, so the script hands the focus back to the new window itself
    fix: "In internal/kwinplace/arm.js, record the windows that exist when the script loads, as `const known = workspace.windowList();` beside `holder`. In `activated(w)`, change the holder update from `if (fresh.indexOf(w) < 0) { holder = w; }` to take w as holder only when it is not in `fresh` and is either in `known` or not a Konsole window: `if (fresh.indexOf(w) < 0 && (known.indexOf(w) >= 0 || !isKonsole(w))) { holder = w; }`. A Konsole window activated before its windowAdded then never becomes the holder, and a window the operator focuses after the load still does. Unverified: that KWin 6 activates a Wayland window before it emits windowAdded (the KWin source was not readable here), and that `workspace.windowList()` is exposed to KWin 6 JavaScript scripts; the fix is harmless if KWin emits windowAdded first."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: cmd/lym/daemonwakeups_test.go:70
    summary: the deleted internal/kwinplace/parentwait.go is still listed as a declared unbounded wait, in the test list and in PATTERN-daemon-wakeups's background file
    fix: "Remove the entry `\"internal/kwinplace/parentwait.go\",` from `unboundedWaitFiles` in cmd/lym/daemonwakeups_test.go:70; the tier-0 test at lines 233-237 reports a listed file it cannot read as an error. In pattern/PATTERN-daemon-wakeups.md, remove the bullet at lines 136-138 that opens `the window placement's wait for the parent window's place in internal/kwinplace/parentwait.go` and its two continuation lines."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/reedengine/attach_integration_test.go#TestAttach_RealTmux
    summary: no test drives the new ClientPIDs against a real tmux, though every task window's anchor depends on it and the flow tests only stub the listing
    fix: "In internal/reedengine/attach_integration_test.go, extend the `assertAttached` helper of `TestAttach_RealTmux` to also call `e.ClientPIDs()` and assert it: an empty list while no client is attached and after the session is killed, and `[]int{endedSession.cmd.Process.Pid}` once the client started through `startInPTY` is attached. Add the ClientPIDs check to the test's doc comment. Run that one test with `lym gate test --tier 2 ./internal/reedengine -- -run TestAttach_RealTmux`. Unverified: that tmux's `#{client_pid}` equals the pid of the process `startInPTY` starts, which runs the tmux binary directly (attachgeometry_integration_test.go:74)."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/kwinplace/flow_test.go:40
    summary: four rows of TestFlow_PlaceCountsFromTheParentOrchWindow re-pin process-walk corners TestOrchDesktop already covers
    fix: "In TestFlow_PlaceCountsFromTheParentOrchWindow, drop the rows `AClientWhoseOwnWindowShowsIt` (covered by TestOrchDesktop `AWindowOfTheClientItself`), `NoAttachedClientLeavesTheWindow` (covered by `NoClient`) and `AnOrchWindowOnEveryDesktopLeavesTheWindow` (covered by `ATerminalOnEveryDesktop`). Keep `AnOrchWindowKWinDoesNotShowLeavesTheWindow` as the one row of the left-where-it-opened path and `AnUnlistedSessionLeavesTheWindow` for the listing failure only orchAnchor handles. Unverified: that the kept rows still fail once the unanchored path is broken."
---

### [MEDIUM] A new window activated before windowAdded is taken as the focus holder

**Location:** `internal/kwinplace/arm.js:75`

**Issue:** `activated(w)` makes any window not in `fresh` the holder, and `fresh` is filled only in `added()`.
Should KWin activate the new Konsole window before it emits `windowAdded`, the new window becomes `holder`.
At the claim, `workspace.activeWindow === w` calls `giveFocusBack`, which sets the focus to `holder`, the new window itself.
The focus then stays on the new window, the case the board entry's focus point rules out.
No test drives the script inside KWin, so no gate would notice.

### [MEDIUM] The deleted parent wait is still declared as an unbounded wait

**Location:** `cmd/lym/daemonwakeups_test.go:70`

**Issue:** The diff deletes `internal/kwinplace/parentwait.go`, but `unboundedWaitFiles` still lists it.
The tier-0 check at lines 233-237 reports a listed file it cannot read with `t.Errorf`.
`pattern/PATTERN-daemon-wakeups.md:136-138` still describes the wait as one of the repository's declared waits.
The rule document describing the removed wait must change in the same diff.

### [MEDIUM] No test pins the client listing that every anchor depends on

**Location:** `internal/reedengine/attach_integration_test.go#TestAttach_RealTmux`

**Issue:** `Engine.ClientPIDs` (`internal/reedengine/attach.go:185`) and `sessionClientPIDs` (`internal/reedcli/placewindowchild.go:194`) are reached by no test.
The kwinplace flow tests stub `ParentClients`.
The reedcli integration test checks only that `ParentClients` is non-nil.
A wrong session target or format field would leave every task window unanchored, which brings back the reported fault while every gate stays green.
`TestAttach_RealTmux` already attaches a real client and asserts `ClientAttached`, so it can hold the check.

### [LOW] Flow-test rows duplicate the process walk's table

**Location:** `internal/kwinplace/flow_test.go:40`

**Issue:** `TestOrchDesktop` is the pure core's table and covers the walk's corners.
The flow test repeats four of them through the full placement: own-window client, no client, no window and a window on every desktop.
The flow test needs only one row of the left-where-it-opened path, plus the listing failure.

## Rejected

- code-correctness finding 2 (flow.go: disarm unloads the script before it claims the window): `awaitWindow` finds the window through `Window.Matches`, which needs both the pid and a caption holding the title (`internal/kwinplace/snapshot.go:57`). The script claims the window on that same caption change, so it has claimed the window before any query sees it.
- code-correctness finding 3 (arm.js: a missing desktop or output drops the focus guard): the told desktop is read from a query moments before the load. Only a desktop removed in that gap reaches the branch, and the placement after the launch still places the window. That case is too rare to justify changing the report contract.
- code-scope finding 1 (the root-task half of the board's test is met only by name): at the kwinplace level, a root task and a beam member differ only in which session `ParentClients` lists. `TestPlacementRequestAndRetileWindowMode` pins that a root task's parent is the prime. The flow test pins next and same with the orch window off the active desktop. The untested real listing is F3.
- code-affected-set NIT (the "parent's place" wording at placewindowchild_integration_test.go:238): it is on a line the diff does not change, and it reads correctly in its context.

## Focus verdicts

- **Shared Konsole process.** Not a defect in the common case.
  lym opens its windows with `--separate` (`internal/termwindow/termwindow.go:136-147`, `internal/areacli/hostexits.go:60`).
  In the recorded neve state, each Konsole pid shows one window, the retitled orch window included.
  An operator Konsole process with windows on several desktops yields no anchor, and the log says why, as `OrchDesktop` documents.
- **The session the walk asks.** Correct.
  `hubgeom.ParentOf` returns the beam's worktree for a beam member and "" for a root task, which `placementRequest` maps to the prime.
  `sessionClientPIDs` builds that worktree's reed geometry, whose session is the one its orch runs in.
- **A nil `ParentClients`.** No panic path.
  `needsAnchor` is false for a prime window and under off.
  Every non-prime request from `placementRequest` sets it.
  `hostPlacementRequest` is prime.
- **The guard and the disarm.** A claimed script ends at the latest at the 200 ms guard, inside `Disarm`'s two reads 250 ms apart, so it is not logged as a miss.
  The window is found only once its caption carries the title (see Rejected).
  A window KWin activates before its title arrives is in `fresh`, so the claim hands the focus back.
  The window activated before `windowAdded` is F1.
- **A failed plan.** `ArmDesktop` still arms with an empty desktop, which `arm.js` reads as focus-only.
  `errors.Join` keeps the plan error non-nil, and `armHandedWindow` logs it.
- **The board entry's scope.** Leaving a window where it opened, the log of why, and next and same with the orch window off the active desktop are pinned by `TestFlow_PlaceCountsFromTheParentOrchWindow`.
  The claim that the machine layer is per hub holds: `configengine.MachineFile` puts it under each hub's board directory (`internal/configengine/layers.go:177`).
- **Merge danger.** No record format or config meaning changes.
  `Unanchored` is an in-memory field of `ReportUpdate`, and `places.json` entries keep their keys.
  `ClientPIDs` only adds.
  The two-way call and the `kwinplace` radius hold.
- **Test economy and loosened checks.** The redundant flow rows are F4.
  The `ModeOf` assertion dropped from `hostexits_test.go` goes with the field it read.
  `TestPlan`'s row of an anchor that names no desktop changed with the rule the board entry asks for, which is not a loosening.
