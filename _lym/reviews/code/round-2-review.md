---
verdict: BLOCKING
prior:
  - id: F1
    status: open
    answer: "The parent ruled option (a) in creel #4831 from ly:orch, and the finding is ruled in scope. The code does not do it yet: budget.go#rerunOnOwnSlots still calls e.pool.AcquireSlots directly, and no commit of the range carries a Pattern-Departure trailer. Carried as F14 with class design."
  - id: F2
    status: resolved
    answer: A repository grep for PackageBudget( finds no definition or caller, and gateslot's doc.go no longer names it.
  - id: F3
    status: resolved
    answer: budgetRerun merges any non-zero re-run exit once budgetRerunVoid is empty, rerunTime voids with "it failed in the re-run", and TestBudgetJudgment holds the package-level failure row.
  - id: F4
    status: resolved
    answer: budgetRerun folds again.strayLine into the causes and sets exit 1 before a voided return. A non-void failing re-run carries the stray line through again.causes, which runTierChecked fills (tierrun.go:167).
  - id: F5
    status: resolved
    answer: FailedTests passes over indented budget finding lines, does not refuse a block made only of finding lines, and refuses a report that names no test at all. TestWatchdogLine covers the mixed report and the budget-only report.
  - id: F6
    status: resolved
    answer: TestGateTest_PackageBudget counts each fixture package's launches in Launches and wants exactly one.
  - id: F7
    status: resolved
    answer: TestBudgetJudgment passes every row through e.report into budgetRuns.add and checks othersStand per row.
  - id: F8
    status: resolved
    answer: observeBudget holds top-level passes in pendingTests and folds them only on an uncached closing pass.
  - id: F9
    status: resolved
    answer: owningPackageDir returns a Go file's own directory when no testdata, underscore or dot part was cut.
  - id: F10
    status: open
    answer: "The fixer deferred it until F1 was ruled. The parent ruled F1 option (a) and named F10's farm-route budget test in scope under it (creel #4831). No test reaches checkBudget on the farm route yet. Carried as F15."
  - id: F11
    status: resolved
    answer: TestConfigSpec_SetNestedKeys asserts CategoryGuard for both keys.
  - id: F12
    status: resolved
    answer: The three wording assertions are gone, and the record assertions remain. The Loosened-Check trailers name the record assertions that still pin each fact.
  - id: F13
    status: resolved
    answer: The constant is now budgetWayForward, unexported.
findings:
  - id: F14
    carries: F1
    severity: BLOCKING
    class: design
    location: internal/gatecli/budget.go#rerunOnOwnSlots
    summary: "Under the parent's ruling, option (a), the farm route's budget re-run must take this machine's tier slots through acquireSlot, so that the wait record and the slots phase are written as in rerunAfterFarm. rerunOnOwnSlots still calls e.pool.AcquireSlots directly, and no commit carries the Pattern-Departure trailer the ruling asks for. The site it serves is internal/gatecli/farmroute.go:159."
    fix: "In internal/gatecli/budget.go#rerunOnOwnSlots (package gatecli, where acquireSlot, releaseSlot, tierName, runPhase, phaseRunning and the execution fields are all visible), replace the e.pool.AcquireSlots call with `lease, _ := acquireSlot(e.ctx, io.Discard, e.pool, e.location, e.request, tierName(run.number), run.tier.Slots, e.priority)`. acquireSlot (internal/gatecli/run.go:1003) sets the phaseSlots phase, writes and removes the gateslot wait record, and on a failure other than a cancel writes an output.Err envelope to its out argument. Passing io.Discard keeps a second error envelope off the call's stdout, where the call still prints its own result; io is already imported in budget.go. When lease is nil, return `tierResult{}, \"its slots on this machine could not be taken\"`. Keep `defer releaseSlot(lease, e.request.root)`. Before the rerunInSlots call, add `if e.request.phase != nil { e.request.phase(runPhase{State: phaseRunning, Tier: tierName(run.number)}) }`, as rerunAfterFarm does at farmroute.go:208-210. Keep farmroute.go:157-159, the runFarm doc comment and the gatecli doc.go sentence on the farm run's budget re-run as they are. Per the parent's ruling, the fix commit carries a trailer `Pattern-Departure: PATTERN-gate-slot — D3 keeps the farm lease until the budget re-run ends and adds no other slot holder; the re-run instead takes this machine's tier slots, because internal/gateslot/farmlease.go ends a lease when its one run returns.` Unverified: whether a non-cancel slot failure should still be logged; if the cause is wanted, log it with logger.Warn before returning."
  - id: F15
    carries: F10
    severity: LOW
    class: design
    location: internal/gatecli/farmroute.go:157
    summary: No test drives the budget re-run on the farm route, either after a farm verdict that stands (farmroute.go:157-159) or in rerunAfterFarm. The parent ruled this test in scope under F1's option (a). Its site is internal/gatecli/farmroute_integration_linux_test.go#TestRunFarmFallsBackAndRerunsLocally.
    fix: "Add one row to TestRunFarmFallsBackAndRerunsLocally in internal/gatecli/farmroute_integration_linux_test.go, the tier1 table that already drives runGreenAware over a real farm (newFarmRig, rig.startFarm) with an observingExecutor and a slot pool of 1. The row's piece prints a go-json package start and a closing pass event with Elapsed 5 for one package, farm and local runs alike. In that row, set exe.budget to newBudgetPolicy(gateslot.Config{PackageBudgetSec: 1}, exe.request) and exe.touched to the package's directory, so the package counts as touched. Assert: one local attempt, during which the lease is released and one slot is held (the observe callback checks both already); phases that include `slots tier6` after `running tier6 <farm>`; and one run record whose BudgetFindings names the package with FirstHost rig.machine and a RerunHost other than rig.machine. Unverified: that rig.prime holds a go.mod whose module path lets touchedPackages and narrowToPackages resolve the package (runModules reads the invocation directory's go.mod), and the exact phase strings the row gets; read newFarmRig and runPhase.String before writing the row. Write the go.mod into the row's tree if the rig has none."
---

### [BLOCKING] The farm route's budget re-run takes its slots without the wait record and slots phase

**Location:** `internal/gatecli/budget.go#rerunOnOwnSlots`

**Issue:** The parent ruled option (a) (creel #4831 from `ly:orch`).
Under that ruling, the farm route keeps its local-slot re-run but takes the slots through `acquireSlot`, with a `Pattern-Departure:` trailer.
`rerunOnOwnSlots` still calls `e.pool.AcquireSlots` directly.
So no wait record is written while it waits, and no `phaseSlots` or `phaseRunning` phase is reported.
`rerunAfterFarm` (`internal/gatecli/farmroute.go:196-213`) writes all three.
`git log 856e0c1d1..HEAD` shows no `Pattern-Departure:` trailer.

### [LOW] The farm route's budget re-run has no test

**Location:** `internal/gatecli/farmroute.go:157`

**Issue:** `checkBudget` runs on the farm route in `runFarm` (after `release()`) and in `rerunAfterFarm`.
No test reaches either call.
`TestRunFarmFallsBackAndRerunsLocally` drives the farm route but sets no package budget.
The fixer deferred this case until F1 was ruled, and the parent's ruling names it in scope.
