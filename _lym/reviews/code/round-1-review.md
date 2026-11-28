---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/reedcli/cli.go:167
    summary: The verb name retile is a repeated literal, in the command's Use and in the group pre-run's skip check, which PATTERN-code-conventions forbids.
    fix: "In internal/reedcli/retile.go (package reedcli) declare `const retileVerbName = \"retile\"` with a one-line doc comment, set `Use: retileVerbName` in retileCmd, and replace `cmd.Name() == \"retile\"` in the PersistentPreRunE of internal/reedcli/cli.go with `cmd.Name() == retileVerbName`. Leave the other verbs' existing literals alone."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/kwinplace/retile.go#planRetile
    summary: A window trimmed as having no zone left on its full home stays in `moving`, so the grid of the desktop it sits on is rebuilt without it, which pulls it out of its zone while the report says it was left where it is.
    fix: "In planRetile, decide every home's members and trim them to room before building any desktop's `others`. Remove each trimmed member's InternalID from `moving`, and repeat the trim until a pass removes nothing, since a window put back among a home's `others` lowers that home's room. Then build each grid's `others` and zones from the final `moving`. Add a TestFlow_Retile row: a window homed on a full d2 that sits on d1, where d1 also gets a grid. Assert that d1's apply order holds the trimmed window in its Zones and leaves it out of Moved, and that the report lists it under reasonFull."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/kwinplace/retile.go#Retile
    summary: A hub window homed elsewhere is untiled from the grid of the desktop it sits on before its home's apply is known to succeed, so a failed later apply leaves it loose over a rebuilt grid.
    fix: "In Retile, when an apply fails, take its members that sit on one desktop (`desktopOf(member.window)`) whose grid this retile builds. If that grid was already applied, re-plan it with those members put back among its `others`, that is out of `moving`, and apply it again, reporting any failure of that re-apply under NotPlaced too. If that grid comes later in the loop, drop the members from its plan's `moving` before it is built. A simpler alternative that holds: apply each grid that windows move into before the grids of the desktops they leave, and rebuild a left desktop only from the members whose destination apply succeeded. Extend AFailedApplyLeavesOnlyItsDesktopsWindows, or add a row, with a window homed on a failing d3 that sits on d2, where d2 also has a grid, and assert the order that puts it back into d2's Zones."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/kwinplace/retile.go#Retile
    summary: Retile discards the ApplyReport and reports every member of a grid whose apply returned nil as retiled, recording it as last seen on its home, even when the window closed or KWin kept it off the desktop; the opening placement records from the report.
    fix: "In Retile, keep the ApplyReport `f.Apply` returns. For each member of the grid, find the AppliedWindow whose InternalID is member.window.InternalID. Count the member as landed only when that window's Desktops equals []string{grid.desktop.ID}: append it to Retiled and to `landed`. Otherwise append an UnplacedWindow with a new reason constant in the `reason…` block, such as `reasonNotLanded = \"KWin did not put it on its home desktop\"`. In retile_test.go, AFailedApplyLeavesOnlyItsDesktopsWindows's h.report returns ApplyReport{} for d3. Make it return an AppliedWindow for each id in order.Moved on order.Desktop, as the harness default in flow_test.go does, and add a row whose apply report omits one moved window."
  - id: F5
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/kwinplace/retile.go#planRetile
    summary: "The entry says the verb moves only lym windows of the hub, but each rebuilt home grid also re-zones and resizes that desktop's other windows (non-lym and other hubs' windows); the diff restates the promise as never moved off its desktop."
    fix: "Leave the code in place and defer to the run's parent, who rules on one of two choices. (a) Accept re-zoning the other windows of a home desktop as within the entry: the opening placement does the same through the same apply script, so no code changes. (b) Narrow the retile: leave untouched every home desktop whose grid would hold a window of no entry of this hub, and report its members under NotPlaced with a reason constant naming that desktop's other windows. The record takes no new entry once this review has begun, so the parent files a correction the record lacks as a board note."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/reedcli/retile.go#retileHubWindows
    summary: The lym reed retile verb has no test, so nothing pins the mapping of the prime's places key to an empty slug, the outside-a-hub refusal or the envelope keys; the Mode closure sits after PreLaunch and NewRunner, where no test without a desktop session reaches it.
    fix: "Move the Mode closure out of retileHubWindows into a package function, such as `retileWindowMode(prime *lymcwd.Location, primeName, machineMode string) func(string) (string, error)`, and pass its result as RetileRequest.Mode. Pin it with a prime row and a task row beside TestPlacementRequest in internal/reedcli/placewindowchild_integration_test.go, using that test's hub fixture, so the prime's name reads its mode over the empty slug. Add a row that runs `reed retile` through clihelp.ExecuteIn at a directory with no Bolt checkout, and assert the error envelope carries the outside-a-hub message with its way forward. Unverified: whether that fixture builds a worktree with no Bolt checkout; if it cannot, build that directory with t.TempDir()."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/kwinplace/retile.go#Retile
    summary: A context that ends after some grids were applied returns before recordRetiled, so the windows that moved go unrecorded, and the verb prints only the error and drops the partial report; Retile's doc says the returned error means no window was placed.
    fix: "In Retile, when ctx.Err() is non-nil after a failed apply, call recordRetiled for `landed` before returning `report, ctxErr`. In internal/reedcli/retile.go, when retileHubWindows returns an error with a non-empty report, print the report's three lists in the error envelope, or name the windows retiled in the error text. Reword the doc line `The returned error is one that kept every window from being placed` to say that a context ending mid-retile is returned with the report of what was done. Add a TestFlow_Retile row whose h.report cancels the context on the second desktop, and assert that the first desktop's member is recorded with LastDesktop set to its home."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/kwinplace/retile_test.go#TestFlow_Retile
    summary: The gridStands branch for a member on another output, the two-screen drift the entry's Seen names, has no row, and neither does recordRetiled's PID guard; removing either check passes every row.
    fix: "Add two TestFlow_Retile rows. (1) Two hub windows on d2 in standing tiles, where one window's Output is set to a second output name: assert an apply order for d2 is issued and both are reported under Retiled, not InPlace. (2) An entry whose window lands, where the harness's report func re-seeds that worktree's entry with a new PID through RecordOpen before returning: assert the entry's LastDesktop is left unchanged."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/kwinplace/doc.go:45
    summary: The package doc's list of when a retile leaves a window omits a mode that cannot be read and a home with no zone left, which Retile's doc, the verb's help and the summary all state.
    fix: "In internal/kwinplace/doc.go, change `It leaves a window where it is while its placement runs or when its worktree's mode is off.` to name a mode that is off or cannot be read. Change `It also leaves a window that is minimized or has no home that is still a desktop.` to add `or whose home has no zone left for it`."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md
    summary: "The Merge danger blast radius names only kwinplace, but the diff also changes internal/reedcli: place-window's mode lookup and error text, now in windowPlacementMode, and the reed group's pre-run skip list."
    fix: "In _lym/landing/summary.md under `## Merge danger`, change `**Blast radius:** kwinplace` to `**Blast radius:** kwinplace, reedcli (place-window's mode lookup and the reed pre-run skip list)`."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/kwinplace/contract_test.go:248
    summary: The real-KWin contract test of apply.js passes a one-item Moved list, so the new loop that moves several windows in one apply is never checked against KWin.
    fix: "In TestContract_TheRealKWinAppliesAsRecorded, open a second window as the test opens `placed`, put both internal ids in Zones and Moved, and assert that the apply report shows both on the target desktop. The test stays tier3, run by hand."
  - id: F12
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:349
    summary: "The internal/kwinplace row says the package holds the `lym reed retile`, but the verb lives in internal/reedcli; kwinplace holds the retile flow."
    fix: "In docs/overview.md line 349, replace `and the `lym reed retile` that puts a hub's windows back in their places` with `and the retile that puts a hub's windows back in their places`."
  - id: F13
    severity: NIT
    class: consistency
    origin: lens:code-tests
    location: internal/kwinplace/retile_test.go:595
    summary: AHeldLockMovesNothing and NoPerDesktopTilingMovesNothing assert substrings of fixed error texts where exact comparison is possible.
    fix: "In AHeldLockMovesNothing, compare err.Error() to the full `kwinplace: placement lock <path> not free within 50ms of waiting` text built from h.flow.lockPath. In NoPerDesktopTilingMovesNothing, compare it to `kwinplace: retiling is unsupported: KWin does not tile each desktop on its own`."
---

### [BLOCKING] The verb name is a repeated literal

**Location:** `internal/reedcli/cli.go:167`, with `internal/reedcli/retile.go` `retileCmd`'s `Use`.

**Issue:** `PATTERN-code-conventions` says a name that can go stale is one named constant and never a repeated literal, and a change never adds another.
The diff writes `"retile"` in `Use` and again in the pre-run's skip check.
If `Use` is renamed alone, the verb quietly starts running the reed pre-run and its `reed.yaml` load, which the comment beside the check says it must not.
`kwinplace.ChildVerbName` on the same line shows the precedent.

### [MEDIUM] A window trimmed from a full home is pulled out of its zone

**Location:** `internal/kwinplace/retile.go#planRetile`.

**Issue:** `moving[window.InternalID] = true` is set while members are gathered, before the capacity trim.
A member trimmed as `reasonFull` stays in `moving`, so the desktop it sits on leaves it out of its `others`.
When that desktop is itself a home with a grid, `apply.js`'s `buildGrid` unmanages the window and builds the zones without it.
The window is left loose over the new grid, though the report says it was left where it is.

### [MEDIUM] A failed apply strands a window that the grid of an earlier desktop left out

**Location:** `internal/kwinplace/retile.go#Retile`, with `planRetile`.

**Issue:** Take a hub window that sits on d2 and is homed on d3.
d2's grid leaves it out, since it is in `moving`, and d2's apply untiles it.
When d3's apply then fails, the window stays on d2 untiled, over d2's rebuilt zones.
The report lists it under `not_placed`, but the retile left it worse off than it was.
Retile's doc says a failed apply leaves only that desktop's windows unplaced, and this case breaks that.

### [MEDIUM] An apply's success is assumed, not read

**Location:** `internal/kwinplace/retile.go#Retile`.

**Issue:** `placeLocked` records where the window landed from the apply's report, through `reportUpdateFrom`.
`Retile` ignores the report.
`apply.js` silently skips a moved id it cannot find, such as a window closed between the query and the apply, and KWin may keep a window off the target.
Either window is then reported `retiled` and recorded with `LastDesktop` set to its home, although it never landed.
The entry asks the verb to report what it moved, and this report states it by assumption.

### [MEDIUM] Re-zoning the other windows of a home desktop against "moves only lym windows of the hub"

**Location:** `internal/kwinplace/retile.go#planRetile`.

**Issue:** Each rebuilt grid takes the desktop's other windows as `others`, and `buildGrid` unmanages and re-tiles them into resized zones.
Those include non-lym windows and other hubs' windows.
The diff narrows the entry's wording to "never moved off its desktop" in `Retile`'s doc, the package doc and the verb's help.
The opening placement re-zones a target desktop's windows the same way through the same script, so this follows from the entry's "same KWin script path".
Whether it falls inside "moves only lym windows of the hub" is the parent's ruling, not the fixer's.

### [MEDIUM] The verb is untested

**Location:** `internal/reedcli/retile.go#retileHubWindows`.

**Issue:** No test reaches the prime's key mapped to the empty slug, the outside-a-hub refusal, the pre-run skip or the envelope keys.
The mode mapping can break silently: the prime would then read its mode over a slug named after itself.
`TestPlacementRequest` pins `windowPlacementMode` only through `place-window`.

### [LOW] A context ending mid-retile drops the report and the records

**Location:** `internal/kwinplace/retile.go#Retile`.

**Issue:** The early `return report, ctxErr` skips `recordRetiled` for the desktops already applied.
The verb prints only the error and drops the partial report.
Both contradict the doc's claim that an error means no window was placed.

### [LOW] Two-screen drift and the PID guard are unpinned

**Location:** `internal/kwinplace/retile_test.go#TestFlow_Retile`.

**Issue:** Every fixture window sits on output `DP`, so no row would fail if `gridStands` stopped checking the output.
That check is what the two-screen drift in the entry's `## Seen` depends on.
No row covers `recordRetiled`'s guard on an entry that has taken a newer window.

### [LOW] Package doc omits two reasons

**Location:** `internal/kwinplace/doc.go:45`.

**Issue:** The doc leaves out the unreadable mode and the full home, which the other descriptions of the same behaviour list.

### [LOW] Blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md`.

**Issue:** The diff rewires `place-window`'s mode lookup, which every opening placement runs, and changes the reed pre-run skip list, yet the radius names only `kwinplace`.
The `two-way` door holds: every binary embeds its own `apply.js` and fills its input in-process, so the `placed` to `moved` key change reaches no other binary.

### [LOW] Multi-window apply never checked against KWin

**Location:** `internal/kwinplace/contract_test.go:248`.

**Issue:** The contract test passes one moved id, so the new loop over `input.moved` has no real-KWin check.

### [NIT] Overview row places the verb in kwinplace

**Location:** `docs/overview.md:349`.

**Issue:** The verb lives in `internal/reedcli`, and kwinplace holds the flow it calls.

### [NIT] Substring checks of fixed error texts

**Location:** `internal/kwinplace/retile_test.go:595`.

**Issue:** Both error texts are fixed, so exact equality is possible and is the stronger assertion.

## Rejected

- Two entries claiming one window through `Window.Matches` (code-correctness F5): it depends on nested titles and a shared PID, which no evidence shows occur, and the opening placement's matching shares the premise.
- Holding the placement lock across every apply (focus 5): each apply waits at most the runner's script-lock bound, and a waiting placement's `lockWait` budget far exceeds a few applies, so this is not a defect.
- The `screen < 0` branch in `Retile`: `Query` fails first with `ErrNoTilingOutput`, and the branch is harmless.
