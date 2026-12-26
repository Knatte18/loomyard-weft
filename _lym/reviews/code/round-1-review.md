---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomshed/verifygate.go:228
    summary: "The verify budget's clock runs through the farm pauses, so an outage longer than darn.verify_budget_min sends the run's parent a notice that blames the gate and never names the farm, and uses up the one notice."
    fix: "Leave the farm pauses out of the budget. In internal/loomshed/verifybudget.go add a budgetClock method that, under c.mu, moves c.start forward by a given duration, and does nothing when the budget is off. In NewVerifyGate (internal/loomshed/verifygate.go), where site.FarmWait is set and the clock is armed around verifytree.Verify, first take `disarm := clock.arm()`; then, when farmWait is non-nil, set site.FarmWait to a copy of *farmWait whose Sleep calls disarm(), calls farmWait.Sleep(ctx, d), moves the clock's start by d, sets disarm = clock.arm() and returns the sleep's error. Keep the disarm() call after Verify, which then cancels the latest timer. Verify calls Sleep on its caller's goroutine (farmOutage.hold), so the variable needs no lock. Leave a nil farmWait as nil. Say in the docs of VerifyBudget.Limit and in the budget sentence of NewVerifyGate's doc that pauses for the farm are not counted. No new test is asked for."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: docs/gate-farm.md:1057
    summary: "The doc says the row halts once its gates have paused four hours in all, but the limit counts anew for every verify call, so a row with several arrivals, a parent merge or both gates can pause longer."
    fix: "In docs/gate-farm.md replace the sentence \"Once they have paused four hours in all, the row halts, and `lym loom resume` runs the gate again.\" with text saying that the row halts once the pauses of one check add up to four hours, that each later check of the row counts its own four hours, and that `lym loom resume` runs the gate again. Leave the code as it is: FarmWait.Limit's doc already says the limit is per verify, and the goal asks only for a bound."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/loom-status-spec.md:185
    summary: The status spec lists a verify as running or waiting for a gate slot and lacks the new note for a verify that waits for the farm.
    fix: "In contracts/specs/loom-status-spec.md extend list item 4 (\"a verify, read from the verify marker, running or waiting for a gate slot\") with \"or waiting for the farm\". After the line \"Its elapsed is measured from the wait start.\" that follows the gate-slot rendering, add that a verify the farm gave no verdict renders `<producer>: verify waiting for the farm <elapsed> (<site>)`, with its elapsed measured from the start of the current pause."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/battencli/dobbynotice.go:268
    summary: The docs of three readers of the verify marker list its states without the new farm state.
    fix: "Three doc comments, no code change. In internal/battencli/dobbynotice.go, VerifyRunning's doc: make the sentence read that a marker that waits for a gate slot or for the farm, or is held by a pause, reads as none running. In internal/loomcli/looparm.go, agentActivityFor's doc: in the list of what reads as activity now, change \"a running verify\" to a running verify or one that waits for a gate slot or for the farm. In internal/battencli/wire.go, readAgentActivity's doc: change \"the running verify\" in the workLive sentence the same way."
---

The change does what the goal asks.
The outage message the goal quotes ends in a farm fault line (`failPlacement` in `internal/gatecli/farmchoice.go`, `closingLine` in `internal/gatecli/closing.go`), which is what `Verify` waits on.
Both named rows get the wait through `resolvePlainGateClosure`, and the red-first gate gets it too.

I ran the tier0 tests of `verifytree`, `loomshed`, `shuttleengine` and `shedadapters`: 3181 passed, 14 skipped, none failed.
I did not run the tier1 tests, which hold the changed integration tests, and read those instead.

The focus questions, in order:

1. The verify gate and the red-first gate wait.
   The run of failed tests alone and the guards gate do not, and neither ends the row on a farm fault.
   The gate fixer's re-runs use the entry's own closure, so they wait too.
2. An operator pause that starts during a farm pause is met at the next pass of the loop.
   No gate slot is held while the verify pauses, and the live marker keeps the step from reading as idle.
   The budget clock is the one timer that misreads the pause (F1).
3. `Waited` reaches the run deadline from every closure that can wait.
   An error return loses it, but an error ends the run.
4. The bound is per verify call, not per row (F2).
5. Budget findings reach the halt reason whole, and `Darn-Write` appends no second way forward.
6. The changed tests keep their old cases.
   Pause growth, the spent limit, the moved deadline and the status note each have a row or an assertion.

### [MEDIUM] The verify budget counts the farm pauses

**Location:** `internal/loomshed/verifygate.go:228`

**Issue:** `clock.arm()` covers the whole `Verify` call, farm pauses included, while the writer's deadline leaves them out.
With the default `darn.verify_budget_min` of 30, an hour's outage sends the parent "the verify gate has run past its 30m0s budget and is at attempt 1", followed by "no verify run has failed yet".
Nothing in the notice names the farm.
`noticeIfSpent` sends only once, so a gate that really overruns after the outage sends no notice.
The outage is the case this change is meant to ride out without a person, and it now wakes the parent with a misleading cause.

### [LOW] The four-hour limit is per check, not in all

**Location:** `docs/gate-farm.md:1057`

**Issue:** `Verify` builds a new `farmOutage` in each call.
A first arrival can pause three hours and end on budget findings behind their baselines; the arrival after the parent merge can then pause four more.
Each later arrival and the red-first gate also count from zero.
The halt text gives only the last check's wait, which is right for a limit per check.

### [LOW] The status spec lacks the farm note

**Location:** `contracts/specs/loom-status-spec.md:185`

**Issue:** The spec defines each rendering of the `waiting` value.
`verifyWaiting` in `internal/loomcli/reviewstatus.go` now also renders `<producer>: verify waiting for the farm <elapsed> (<site>)`, which the spec does not hold.

### [LOW] Marker readers' docs omit the farm state

**Location:** `internal/battencli/dobbynotice.go:268`

**Issue:** `VerifyRunning` returns nothing for a farm marker, but its doc names only the slot wait and the pause.
`agentActivityFor` and `readAgentActivity` count a farm marker as activity, but their docs name only a running verify.
The behaviour is right in all three.

## Rejected

- A farm pause that overlaps an operator pause moves the writer's deadline twice (lens code-correctness, `internal/shuttleengine/wait.go:1682`): true, but it needs both at once and only gives the writer extra time, while a fix would have to carry time spans through three packages.
- Rows for the farm state in the two activity test tables (part of a finding by lens code-affected-set): both readers exclude only the paused state, so the rows would cover no case that broke before.
- A `Darn-Write` reason can hold two ways forward when the parent merge for cost baselines is refused (handler): the refusal's own clause comes from `MergeForBaselines`, not from the appended resume text the goal names, and this diff does not change it.
- A four-hour wait makes about 20 verify logs, which is `verifyLogKeep`, so older logs are pruned (handler): the newest logs, the one a halt names included, are kept, and pruning old ones is the existing rule.
