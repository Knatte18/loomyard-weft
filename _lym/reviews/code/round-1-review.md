---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shedverbs/loop.go:463
    summary: The loop's one immediate transient re-step runs before the driver sees each stop, so a bounded class gets four starts before hand-back where the table grants one, and the loop's retries are counted nowhere.
    fix: "In internal/shedengine/transient.go add a method on TransientClass, DriverBounded() bool, true for TransientAgentStart, TransientBoardClaim, TransientStrandLost and TransientFixerFork, with a doc comment saying the Go driver's rule table settles these within its bound. In internal/shedverbs/loop.go change the condition `transient != \"\" && !restepped` to `transient != \"\" && !restepped && !shedengine.TransientClass(transient).DriverBounded()`, so the loop leaves those classes to the driver's row; this also stops the board claim's first retry running with no board sync. Update the loop's tests that expect an agent-start re-step, and add a loop test row: a board-claim transient failure ends the loop with LoopStopError and no restep on the envelope. Unverified: which other callers of the loop rely on its agent-start re-step; a grep for the loop's callers outside the Go driver must confirm none loses a retry it needs before this lands."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/sheddriver/driverules.go#lymClassOf
    summary: lymClassOf reads the halt entry's Stuck cause for an error stop whose loop state is blocked, so a bootstrap or git-transport failure on the re-step of a gate-attempts or timeout halt is classed as that halt and handed back past the bound instead of getting its network wait.
    fix: "In lymClassOf's blocked branch, return \"\" before the cause switch when `!stop.OK || stop.Kind != \"\"`, so only a verdict stop reads the cause; the budgetExhausted check above it stays first. Add TestDecideDrive rows: an error stop of kind bootstrap, transient git-transport, LoopState blocked, with facts StuckCause gate-attempts and LymSettles true and NetworkCeiling 300 s, wants driveActionRestep with a 15 s wait; the same with LymSettles false wants the same network re-step, not a hand-back."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/boardengine/ownerset_integration_test.go:344
    summary: No test pins that SetOwners wraps a refused or lock-deferred claim push as ErrClaimPushRefused, or that a claim push failing on transport keeps ErrOwnerOriginUnreachable alone; the shedtransient row wraps the bare sentinel by hand.
    fix: "Add rows with Claim set to the owner-write push-failure test near ownerset_integration_test.go:344: a push a held board lock defers asserts errors.Is(err, ErrClaimPushRefused); a transport push failure asserts errors.Is(err, ErrOwnerOriginUnreachable) and !errors.Is(err, ErrClaimPushRefused); the same deferred push with no Claim asserts !errors.Is(err, ErrClaimPushRefused). Unverified: that the test's existing push-failure harness accepts a claim request; read its setup before adding the rows."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/websterengine/verifyfixer.go:249
    summary: No test reaches the cold verify-gate fixer or plan fixer spawn failure, so nothing pins that fixerForkError satisfies errors.Is with ErrFixerFork and the starter's error while keeping its message, which the record's added entry asks a test to pin.
    fix: "In internal/websterengine tests, add a table test driving FixVerifySpawnOrAttach and FixPlanSpawnOrAttach with a starter whose Start returns a sentinel error; for each assert errors.Is(err, ErrFixerFork), errors.Is(err, the sentinel), and that err.Error() starts with the existing \"webster: spawn the cold verify-gate fixer: \" or \"webster: start the plan fixer: \" text; add a shedtransient.Class assertion on the same error returning shedengine.TransientFixerFork if the test package may import shedtransient, otherwise leave that to TestClassAndMark. Unverified: the name of the fake starter the package's tests already use; reuse it."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The Merge danger door reads two-way while the diff adds the stuck_cause key to the status history and three new transient values to the status and envelope, a record format other binaries read.
    fix: "In _lym/landing/summary.md's ## Merge danger section, change the **Door:** line to `**Door:** one-way`; in the section's prose, if any is added, name the new stuck_cause history key and the board-claim, strand-lost and fixer-fork transient values as the format change."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/ownerset.go:194
    summary: Every pushOwnerCommit error but transport is wrapped as ErrClaimPushRefused, including the local HasUnpushed read failure and non-transport push rejections a board sync cannot clear, where the record limits the class to a held lock or a moved ref.
    fix: "Wrap ErrClaimPushRefused inside pushOwnerCommit at the two sites the record names instead of in SetOwners: the held-lock deferral (`attempt == 2` return) and a PushRecorded failure whose PushFailedError class is a rejection of a moved ref; leave the HasUnpushed read error and other push failures unwrapped. Keep the SetOwners doc comment's ErrClaimPushRefused sentence and pass the claim flag into pushOwnerCommit so an owner write with no claim is never wrapped. Unverified: the fabriclayout push-failure class constant that names a rejected non-fast-forward push; read fabriclayout's PushFailure classes and use the one for a moved ref."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/sheddriver/driverules_test.go
    summary: D4 asks that each row match its class by kind or field, never text, but look-alike rows exist only for gate and never-ready text; none pins a session-timeout reason with no cause, or strand, fixer-spawn or claim text with no transient class.
    fix: "Add TestDecideDrive rows that each go to the tackler: a blocked stop at Build whose reason is \"Build (seats): the chair's session timed out and was stopped\" with no StuckCause in facts; a failed producer stop with no transient whose error is \"shuttle: strand \\\"g\\\" has no live pane\"; the same with error \"webster: spawn the cold verify-gate fixer: boom\"; the same with error \"board: the claim was committed and its push was refused\", each with facts LymSettles true and BoardSync true."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/sheddriver/lymsettle_test.go
    summary: No test drives a failing BoardSync and checks that the driver hands back with no re-step record.
    fix: "Add a case to TestGoDriver_BoundedRowsSettleOnceThenHandBack or a new test in lymsettle_test.go: one board-claim stop, steps 1, boardSync returning an error; assert the settle actions are exactly [hand-back], no go-rule re-step record, and the stop report contains \"syncing the board before the re-step\"."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/battencli/driverdeps_test.go:65
    summary: Batten's BoardSync wiring is unpinned, so dropping it would silently remove the board-claim rows for the one recipe that raises the class.
    fix: Add BoardSync to the required-seams map in driverdeps_test.go that the batten wiring test checks.
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/shedadapters/burlerfix_test.go:239
    summary: The gate-attempts cause on burler-fix's failed-gate Stuck is unpinned, so removing it would drop burler-fix gate exhaustion from the gate-attempts row.
    fix: In the burler-fix failed-gate test rows at burlerfix_test.go:239 and :445, assert pointer.StuckCause == shedengine.StuckGateAttempts beside the existing reason and GateSpans checks.
  - id: F11
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The Merge danger blast radius names sheddriver, while the diff also changes shedengine's history fold, the transient classes every shedtransient.Class reader sees, and boardengine's claim errors.
    fix: "In _lym/landing/summary.md's ## Merge danger section, change the **Blast radius:** line to `**Blast radius:** shed`."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/loom-status-spec.md:69
    summary: The status spec's history-entry annotations list routed_to, reroute_capped and block but not the new stuck_cause key.
    fix: "Beside the routed_to, reroute_capped and block annotations at loom-status-spec.md:69-73, add a line saying a Stuck entry whose producer named a cause carries \"stuck_cause\": \"gate-attempts\" or \"session-timeout\", omitted otherwise, and that two halts fold only when their causes match."
  - id: F13
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/sheddriver/drive.go:425
    summary: A failed board sync is handed back under the re-step decision's rule text, so the stop report quotes a re-step rule for a hand-back.
    fix: "At drive.go:425, pass a decision whose Rule reads \"a refused board claim: the board sync failed, hand back\" to handBackStop instead of the re-step decision, keeping the wrapped sync error as the cause."
---

### [MEDIUM] The loop's transient re-step multiplies the table's bound

**Location:** `internal/shedverbs/loop.go:463`

**Issue:** Every driver step spawns a fresh loop, and the loop re-steps any failure with a transient mark once before it stops (`transient != "" && !restepped`).
The diff gives board-claim, strand-lost and fixer-fork a transient mark, and agent-start already had one.
So each stop the driver counts is two failed starts, and with lym's bound of one the producer starts four times before the hand-back.
The board claim's loop retry runs with no board sync, and none of the loop's retries reaches `CountAtRow`.
The record grants one fresh start, and its D3 bound says a lym retry loop never hides a repeating stop.
The change description discloses the loop's re-step, but disclosure does not bring the count within the record's bound.

### [MEDIUM] An error stop at a blocked run reads the halt entry's cause

**Location:** `internal/sheddriver/driverules.go#lymClassOf`

**Issue:** `Stop.Key()` takes the loop state, so a step whose bootstrap fails at a blocked run yields an error stop keyed `blocked`.
`lymClassOf`'s blocked branch then reads the Stuck cause of the newest entry without checking `stop.OK`.
After lym's one re-step of a gate-attempts halt, a `git-transport` bootstrap failure is classed gate-attempts, matches the past-the-bound row (it sits above the network row) and is handed back.
Before this diff it got an uncapped network wait.

### [MEDIUM] The claim refusal's wrap in SetOwners is untested

**Location:** `internal/boardengine/ownerset_integration_test.go:344`

**Issue:** The push-failure rows send no `Claim`, and the claim rows have no push failure, so nothing pins `ErrClaimPushRefused` or the unreachable-origin exception.
`TestClassAndMark` wraps the bare sentinel with `fmt.Errorf`, so it passes whatever `SetOwners` returns.

### [MEDIUM] The fixer spawn failures are untested

**Location:** `internal/websterengine/verifyfixer.go:249`

**Issue:** No test reaches either cold fixer spawn failure, so `fixerForkError`'s two-error `Unwrap` and its kept message are unpinned.
The parent's added entry asks that the test pin the classification on a wrapped error reaching the row.

### [MEDIUM] The door is two-way over a changed status format

**Location:** `_lym/landing/summary.md`

**Issue:** The final-summary spec makes the door one-way for a record format another binary reads.
The diff adds `stuck_cause` to history entries and three new values of the status's and envelope's `transient` field, which older binaries and the dobby's child read.

### [LOW] ErrClaimPushRefused wraps more than the record's two causes

**Location:** `internal/boardengine/ownerset.go:194`

**Issue:** The wrap covers every non-transport error of `pushOwnerCommit`, a local `HasUnpushed` read failure and an auth or permission rejection among them.
A board sync cannot clear those, yet each gets a sync and a re-step.

### [LOW] Look-alike rows miss four of the classes

**Location:** `internal/sheddriver/driverules_test.go`

**Issue:** Only the gate text and never-ready text have look-alike rows, so a row that matched session-timeout, strand, fixer or claim text would pass the tests.

### [LOW] A failed board sync is untested

**Location:** `internal/sheddriver/lymsettle_test.go`

**Issue:** The test's `boardSync` always succeeds, so the sync-failure hand-back in `settleStop` is unpinned.

### [LOW] Batten's BoardSync wiring is unpinned

**Location:** `internal/battencli/driverdeps_test.go:65`

**Issue:** The required-seams map lacks `BoardSync`, and an unwired seam removes the rows silently.

### [LOW] Burler-fix's gate-attempts cause is unpinned

**Location:** `internal/shedadapters/burlerfix_test.go:239`

**Issue:** The failed-gate rows assert only the reason and gate spans, and no `StuckCause` appears in the file.

### [LOW] The blast radius names one package of several

**Location:** `_lym/landing/summary.md`

**Issue:** A wrong change here breaks shed runs at large: `foldsInto` changes every run's history fold, and `landingshed`, `loomshed` and `beamcli` read the new transient classes, besides the driver.

### [LOW] The status spec lacks the stuck_cause key

**Location:** `contracts/specs/loom-status-spec.md:69`

**Issue:** The spec lists the other per-entry annotations, so its history schema is now incomplete.

### [NIT] A failed sync quotes the re-step rule

**Location:** `internal/sheddriver/drive.go:425`

**Issue:** `handBackStop` takes the re-step decision, so the report's rule line says "sync the board, then re-step" for a hand-back.

## Rejected

- The removed `TestGoDriver_HandBackClassOfAStop` row for an exhausted bounce budget is no loosened check: `TestGoDriver_BoundedRowsSettleOnceThenHandBack`'s budget row still asserts the class, `settle: orch` and the history index of a handed-back budget stop, no looser.
- The budget re-step does perform the parent's resume: `stepLocked` re-calls the blocked row's producer, and `episodeStuckCount` ends the episode at the `BudgetCapped` entry, so the re-step grants one more budget for loom and batten alike. The only start check on a blocked run is Finalize's guard.
- No doc, stencil or role text is left stale by the budget row: `orch-role.md`, `shed-template-driver.md`, `arbiterstop`'s eligibility texts and `shedengine/doc.go` stay true, since a stop past lym's bound still goes to the parent, whose resume grants one more budget.
- The scope lens found every change traced to a goal point or added entry, and none unbuilt.

## Focus departures

- "Reachability of each class from its raise site to decideDrive: ... whether a strandGoneError or never-ready start is flattened into text on the way." The seat engine's never-ready start is re-wrapped with `ErrNotStarted` in `multillm.go`. Whether a lost strand inside a seat run reaches the producer as `ErrStrandGone` or only as an outcome string went untraced: `seatengine` reports seats through `StartError` strings and outcome values. The finding list holds nothing on it.
- "Board claim retry: ... that Sync followed by a re-step of Worktree-Create can succeed with the claim already committed locally, and what happens when Sync is skipped or fails." The failed-sync path was read, and the re-step re-runs `claimBoardEntry`'s pull-then-commit. Whether `writeOwners` writes nothing over a claim already committed and pushed went unverified.
