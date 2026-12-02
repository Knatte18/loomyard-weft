---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: lens:code-scope
    location: internal/gatecli/farmroute.go:157
    summary: After a farm attempt whose verdict stands, the budget re-run releases the farm lease and takes fresh local slots through rerunOnOwnSlots, where D3 asks the gate to keep the farm lease until the re-run ends and add no other slot holder.
    fix: "Two choices, for the run's parent to settle. (a) Accept the local-slot re-run after a farm attempt: keep farmroute.go:157-159 and budget.go#rerunOnOwnSlots as they stand, but take the slots through acquireSlot (internal/gatecli/run.go:1003) rather than a bare e.pool.AcquireSlots, so the wait record and the slots phase are written as for the farm's local rerun in rerunAfterFarm; the doc lines in internal/gatecli/doc.go (\"A farm run's budget re-run takes the tier's slots on this machine\") and the runFarm doc comment stay. (b) Build what D3 asks: a farm lease that hosts a second run, which internal/gateslot/farmlease.go:112 rules out today (\"The lease is over once Run returns\"), so it needs a farm protocol change in internal/gateslot/farmlease.go and the farm server side; runFarm then calls checkBudget before release() with a rerunner that runs the narrowed run through the same lease."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/gateslot/config.go#PackageBudget
    summary: Config.PackageBudget has no caller in production code or tests, which breaks PATTERN-test-only-code (every other function is reachable from a main package), and it duplicates budgetPolicy.budgetOf.
    fix: "Delete the method `func (c Config) PackageBudget(pkg string) (seconds int, exempt bool)` and its doc comment from internal/gateslot/config.go. Delete the sentence \"Config.PackageBudget returns a package's budget.\" from internal/gateslot/doc.go (the gate.package_budget_exempt paragraph). In _lym/landing/summary.md, delete the line \"`Config.PackageBudget` returns a package's budget.\" from the Config bullet."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/budget.go#budgetRerun
    summary: A budget re-run that fails at package level with no failed test, such as a TestMain exit, an init panic or a test-binary build failure, is not merged as a failure, so checkBudget marks the result budget-only and rerunTime names it as a failed test.
    fix: "In budgetRerun (internal/gatecli/budget.go), once budgetRerunVoid returned empty, treat any non-zero again.record.ExitCode as the re-run's failure: change the condition `len(again.record.Failures) > 0 || again.strayLine != \"\"` to `again.record.ExitCode != 0`, keeping the merge of again.failures (which holds package failures too), record.Failures, Failed, the causes and the exit code. In rerunTime, change the void text \"a test of it failed in the re-run\" to \"it failed in the re-run\", and update the matching RerunVoid literal in the TestBudgetJudgment row \"a failing test in the re-run fails the call beside the first time's finding\" (internal/gatecli/budget_test.go). Add one row to that table whose re-run returns record ExitCode 1 with no Failures, failures []runFailure{{pkg: pkgA}} and a package-level fail event, wanting wantExit 1, wantFailures 1 and wantBudgetOnly false."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/budget.go#budgetRerun
    summary: A re-run voided by a timeout, process cap, memory stop, shortage or crash returns before the stray-file check, so a file the re-run left never fails the call, and the next call's untracked listing already holds it.
    fix: "In budgetRerun (internal/gatecli/budget.go), before `if void := budgetRerunVoid(e, again); void != \"\"`, fold a stray line in: when again.strayLine != \"\", append again.strayLine to result.causes and set result.record.ExitCode to 1 and Outcome to \"failed\" when it is 0; then let the void return follow. Keep the stray line out of the later failure branch so it is not added twice."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/gateslot/runlog.go#FailedTests
    summary: A mixed result's failure report holds the indented budget finding line among its run's causes, and FailedTests refuses on any two-space line that names no test, so the flaky rerun sites fall back to the whole verify command instead of keeping the budget findings out of the existing path as D4 asks.
    fix: "In FailedTests (internal/gateslot/runlog.go:622), before the `case strings.HasPrefix(line, \"  \")` branch, add a case that passes over a line whose text after its leading spaces starts with budgetFindingPrefix. A run block whose only lines are budget finding lines must then not refuse when the next run header comes (`tier >= 0 && named == 0`) nor at the end (`named == 0` checks the last block alone): count the named tests over the whole report for the closing check, and refuse a run header only when the previous block held a line that was neither a named test nor a budget finding line. Add a row to TestWatchdogLine (internal/gateslot/watchdogline_test.go) with a report holding `tier0 (exit 1)` with `  example.com/m/a TestA:` and the indented finding line, asserting FailedTests returns TestA with ok true; keep the existing budget-only assertion that it returns false."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/budget_integration_test.go:112
    summary: No test would catch the budget re-run's launches leaking into Launches, which would inflate lym gate report's per-package sums; the integration test checks only BudgetRerun.
    fix: "In TestGateTest_PackageBudget (internal/gatecli/budget_integration_test.go), after the BudgetRerun loop, assert that record.Launches names each of touched, untouched and exempt exactly once (count the launches per Package). Unverified: that the assertion fails once budgetRerun appends again.record.Launches to Launches; check it by that mutation before keeping it."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/budget_test.go#TestBudgetJudgment
    summary: No gatecli test drives a mixed result through report and budgetRuns to the closing `other failures. stand` budget line; if budgetOnly stopped reaching runEnd, a mixed result would read as budget-only downstream and lose its rerun and fixer path.
    fix: "In TestBudgetJudgment (internal/gatecli/budget_test.go), give the execution a runLogDir of t.TempDir(), pass each row's checkBudget result through e.report(run, got, slotWait{}), feed the runEnd to a budgetRuns value with add, and assert its othersStand: false for the budget-only rows and true for the row \"a failing test in the re-run fails the call beside the first time's finding\". Unverified: that report runs with the execution's other fields at their zero values (observer, phase, slug, tierList); read report, printStartedLines and addFailedRuns in internal/gatecli/run.go and copies.go before relying on it."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/counters.go#observeBudget
    summary: A cached result replays its test-level pass events before the package's `(cached)` output line, so cached test times enter the package's top-level test times, which D2 says add nothing.
    fix: "In observeBudget (internal/gatecli/counters.go), hold top-level test passes in a pending map per package, reset on the package's start event, and fold the pending times into timing.tests only on the package's closing pass when cachedRun is false; drop them on a cached close or a fail. Add the pending map as a field of goJSONCounter beside cachedRun."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/budget.go#owningPackageDir
    summary: A Go file deleted together with its package directory climbs to the nearest existing parent holding Go files, so an untouched parent package counts as touched and is re-run, against D3's no dependents added.
    fix: "In owningPackageDir (internal/gatecli/budget.go), when rel ends in `.go` and no testdata, underscore or dot part was cut, return the file's own directory without climbing: a Go file's directory is its package's, deleted or not, and a deleted package's directory matches no measured package. Keep the climb for every other path."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gatecli/farmroute.go:157
    summary: No test reaches the budget re-run on the farm route, neither after a farm verdict nor in rerunAfterFarm.
    fix: "Once F1 is settled, add one budget case to the existing farm route integration test in internal/gatecli/farmroute_integration_linux_test.go: a hub gate with package_budget_sec 1 and a touched package sleeping past it, asserting the call fails with one BudgetFindings entry whose FirstHost is the farm machine. Unverified: that the farm test's hub fixture takes extra gate keys and a slow fixture package; read its setup before writing the case."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gateslot/config_test.go#TestConfigSpec_SetNestedKeys
    summary: No test pins the Guard classification of package_budget_sec and package_budget_exempt, so a reclassification that lets a task layer exempt its own package would pass.
    fix: "Add an assertion to an existing ConfigSpec test in internal/gateslot/config_test.go that ConfigSpec() classifies PackageBudgetSecKey and PackageBudgetExemptKey as configengine.CategoryGuard. Unverified: the field of configengine.Spec that holds the category map; read ConfigSpec in internal/gateslot/config.go for its name."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/gatecli/budget_integration_test.go:560
    summary: The integration test asserts the wording of human-read stderr lines (the re-run announcement, the notice and the finding line) whose facts the record assertions below them already pin.
    fix: "In TestGateTest_PackageBudget (internal/gatecli/budget_integration_test.go), delete the three linesWith assertions on the re-run announcement, the budget notice and the budget finding line, and the linesWith helper if nothing else uses it; keep the machine-read budget line assertion and the record assertions. Unverified: that the BudgetRerun loop still fails when the untouched package is re-run; it does when that package's launch lands in BudgetRerun."
  - id: F13
    severity: NIT
    class: consistency
    origin: lens:code-scope
    location: internal/gateslot/runlog.go#BudgetWayForward
    summary: BudgetWayForward is exported though only gateslot's own renderers read it.
    fix: "Rename BudgetWayForward to budgetWayForward in internal/gateslot/runlog.go, at its declaration and in BudgetLine and BudgetFindingLine, with its doc comment opening updated."
---

### [BLOCKING] The farm route's budget re-run gives up the farm lease and takes new local slots

**Location:** `internal/gatecli/farmroute.go:157`, `internal/gatecli/budget.go#rerunOnOwnSlots`

**Issue:** D3 and the Delivers line ask that the re-run hold "its farm attempt's lease, which the gate keeps until the re-run ends", and the record's Constraints add that it "adds no other slot holder".
`runFarm` calls `release()` and then `checkBudget` with `rerunOnOwnSlots`, which waits on `e.pool.AcquireSlots` for the tier's local slots.
No `Pattern-Departure:` trailer covers it.
The change description explains it: `FarmLease.Run` ends the lease (`internal/gateslot/farmlease.go:112`, "The lease is over once Run returns"), so D3's route needs a protocol change.
The reason holds, but it changes the settled design, so the parent has to rule on it.
`rerunOnOwnSlots` also skips `acquireSlot`, so the wait record and slots phase that the farm's own local rerun writes are missing here.

### [BLOCKING] `Config.PackageBudget` is unreachable code

**Location:** `internal/gateslot/config.go#PackageBudget`

**Issue:** A repository grep for `PackageBudget(` finds only the definition.
`PATTERN-test-only-code` requires every non-test function to be reachable from a `main` package.
The lookup duplicates `budgetPolicy.budgetOf` in `internal/gatecli/budget.go`.
`internal/gateslot/doc.go` and the change description both advertise it.

### [MEDIUM] A package-level failure in the budget re-run reads as budget-only

**Location:** `internal/gatecli/budget.go#budgetRerun`

**Issue:** `budgetRerun` merges the re-run's failure only when `again.record.Failures` holds a test or a stray line stands.
Take a re-run that exits 1 with only a package `fail` event, from a `TestMain` exit, an init panic or a build failure.
`runnerCrash` reads no signal from exit 1, so `budgetRerunVoid` passes it.
`rerunTime` then voids the package as "a test of it failed in the re-run", and `checkBudget` marks the result budget-only.
D3 wants a failing re-run to fail the call on that failure, as a mixed result.

### [MEDIUM] A voided budget re-run drops its stray-file failure

**Location:** `internal/gatecli/budget.go#budgetRerun`

**Issue:** `runTierChecked` sets the stray line and exit 1 (`internal/gatecli/tierrun.go:190-201`).
`budgetRerun` returns on any void before its stray check, so the stray line reaches only the log.
The next call's untracked listing already holds the file, so it never fails.

### [MEDIUM] A mixed result's failure report stops `FailedTests` from naming its failed tests

**Location:** `internal/gateslot/runlog.go#FailedTests`

**Issue:** The finding line joins its run's causes, indented two spaces under the run.
`FailedTests` (`internal/gateslot/runlog.go:634-640`) refuses on any two-space line that is not `<package> <test>:`.
A mixed result therefore makes the landing verify's flaky rerun fall back to the whole verify command.
D4 asks for a mixed result to take the existing path with its budget findings kept out of it.
The new `TestWatchdogLine` assertion covers only a budget-only report, where refusing is right.

### [MEDIUM] Nothing pins the re-run's launches out of `Launches`

**Location:** `internal/gatecli/budget_integration_test.go:112`

**Issue:** D3 keeps the re-run's measurements out of `Launches` so that `lym gate report` sums count the first run alone.
The integration test asserts `BudgetRerun` and never `Launches`.

### [MEDIUM] No gatecli test carries a mixed result to the `stand` budget line

**Location:** `internal/gatecli/budget_test.go#TestBudgetJudgment`

**Issue:** The `budgetOnly` flag travels from `checkBudget` through `report` into `runEnd`, and then through `budgetRuns.add`.
`TestBudgetJudgment` stops at `tierResult.budgetOnly`.
The integration test checks only the `none` form.
A break on that path would make every mixed result read as budget-only to the verify sites.

### [LOW] Cached test replays add to the top-level test times

**Location:** `internal/gatecli/counters.go#observeBudget`

**Issue:** `cachedRun` turns on only at the package's `(cached)` output line, which `go test` prints after it replays the test events.
The replayed passes add to `timing.tests`, and through them to a finding's slowest tests whenever the package was measured in another command.

### [LOW] A deleted package directory marks its parent package touched

**Location:** `internal/gatecli/budget.go#owningPackageDir`

**Issue:** `holdsGoFile` reads no entries from a directory that no longer exists, so the walk climbs to the nearest parent holding Go files.
That parent's package then counts as touched with no file of its own changed.

### [LOW] The farm route's budget re-run has no test

**Location:** `internal/gatecli/farmroute.go:157`

**Issue:** Only a farm route reaches `checkBudget` in `runFarm` and in `rerunAfterFarm`, and no farm test sets a package budget.

### [LOW] The guard classification of the two keys is unpinned

**Location:** `internal/gateslot/config_test.go#TestConfigSpec_SetNestedKeys`

**Issue:** D1 makes both keys guard keys so that no run's agent can lift its own package's budget.
No test reads their category.

### [LOW] The integration test asserts the wording of human-read lines

**Location:** `internal/gatecli/budget_integration_test.go:560`

**Issue:** The assertions on the re-run announcement, the notice line and the finding line repeat facts that the record assertions below them already pin.
Those lines are read only by people.

### [NIT] `BudgetWayForward` is exported with no outside reader

**Location:** `internal/gateslot/runlog.go#BudgetWayForward`

**Issue:** Only `BudgetLine` and `BudgetFindingLine` in the same file read it, and the record's Exports line does not list it.

## Rejected

- code-scope's LOW on `Config.PackageBudget` as unrequested scope: merged into F2, which raises the same defect as a `PATTERN-test-only-code` violation.
- code-tests' severity of MEDIUM for the untested farm budget re-run: lowered to LOW in F10. A break there voids the re-run and leaves the first time standing, which fails more calls rather than landing wrong code, and F1 may change that path.

## Focus departures

None of the focus directives was departed from.
Their verdicts:
- The local-slot and farm-lease question is F1.
- The kill handling of a shortage, crash, memory stop or no-verdict re-run is correct as code, apart from F3 and F4.
- The judgment order and edge cases match D2 and D3, apart from F3.
- The counter sum over commands and covering tiers is correct; F8 covers the cached replay.
- The touched set maps testdata and non-package subdirectories correctly, and renames list both paths; F9 covers deletions.
- `BudgetLine` round-trips through `FindBudgetFindings`, and `NamedFailedTests` names no test from a finding line; F5 covers `FailedTests` on a mixed report.
- The config keys are guard keys, the refusals and warning load as D1 asks, and no way forward names the exemption key.
- The droppable notice is limited to an un-narrowed `finalize` call, and the report lists the newest time.
- Scope: the declared PATTERN text lands verbatim, and the change description carries D6's seed instruction with the key, its list shape and the Merge danger lines.
- Tests: no assertion that existed at the review base is loosened; F6, F7, F11 and F12 cover the gaps.
