---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/testreach/testcounts.go:53
    summary: countTests counts every two-argument method call named Run as a subtest, so an assertion that calls gitexec.Run(args, dir), shed.Run or runner.Run in an existing test raises the count and fails the gate, against the documented rule that an added row or assertion counts nothing
    fix: "In countTests, count a two-argument Run call only when its second argument is a function literal whose single parameter has type *testing.T or *testing.B, or when its receiver is an identifier that names a *testing.T or *testing.B parameter of an enclosing function declaration or function literal. Add rows to TestChangedTests in internal/testreach/changedtests_test.go: an existing test that gains a gitexec.Run(args, dir) call keeps its count, and a literal t.Run subtest still raises it by one. Reword the subtest-call sentence in the TestCounts doc comment, internal/testreach/doc.go, internal/gatecli/budgetdoc.go, pattern/PATTERN-test-speed.md and the change description's 'Every two-argument Run call counts' decision to the new rule."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/testcounts.go#readTestCounts
    summary: A package that the diff moves or renames with its tests unchanged counts as N tests against 0 at the merge base, because its new import path has no test files there, so a pure move fails the gate and its only way out is a raise that also drops the package's cost baselines
    fix: "In readTestCounts, judge a head package with no test file at the merge base against the base counts of the packages whose test files the diff renames into it. Read the rename pairs from git diff --name-status --find-renames against the merge base. parseChangedPaths in internal/impactset/derive.go flattens them, so add an exported reader of old-to-new pairs beside ChangedPaths in internal/impactset. Add a row to TestBudgetFindings_OverAHubsBranches, or a pure-core row if the pairing lands in a function of its own: a branch that git-moves a package directory with its tests unchanged gets no TestCountFindings. Update the count section of internal/gatecli/budgetdoc.go to say a moved package keeps its source's count."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/testcounts.go:34
    summary: checkTestCounts lifts a count finding whenever any task's stated rise of the package holds, so a second task can add top-level tests unstated for as long as another task's rise lasts
    fix: "Add to internal/gateslot/baseline.go an exported PackageBaselines method, such as RaisedBy(pkg, slug string, now time.Time) bool, that reports whether a holding BaselineRaise of pkg has Slug == slug. In checkTestCounts, replace e.costBaselines().Holds(pkg, e.ratchet.now) with e.costBaselines().RaisedBy(pkg, e.slug, e.ratchet.now); e.slug is the execution's task slug, the one keepMeasurements uses. Reword the hold sentences of checkTestCounts' doc comment, budgetdoc.go, the baseline raise Long help in baselineraise.go and PATTERN-test-speed.md to say that only the task's own rise passes its count. In TestBudgetFindings_OverAHubsBranches, add a raise under another slug before the task's own raise, and expect the finding to stand after it."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/verifytree/verify.go:179
    summary: A webster, landing or weaver verify that stops on a test count finding alone says the packages are over their time budget or their cost baseline, and its way forward names neither a row or an assertion nor a raise for a test count
    fix: "Change BudgetStopLead in internal/verifytree/verify.go to name the test count too, such as \"only failures are test packages over their time budget, their cost baseline or their merge base's test count: \". In BudgetAdviceReturning's last return, after the cut-tests clause, add that a new test becomes a row or an assertion of an existing table-driven test or flow. Widen the raise clause to \"for a cost or a test count the change must raise\". Update the BudgetOnly doc comment to match, then fix any test that asserts the old wording."
  - id: F5
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/gateslot/baseline.go#RaiseBaselines
    summary: "The one raise verb that states a new test also replaces the package's PackageBaseline with the raise alone, dropping its cost baselines in every tier, and the task's landing then sets new baselines from whatever it measured. A change that needs one new test can therefore raise its processes, git calls and CPU time with no cost finding."
    fix: "Choose one. (a) Accept the coupling the change description states: leave the code, and state in the baseline raise Long help and PATTERN-test-speed.md that a test count rise also opens the cost ratchet until the landing. (b) Separate the two rises: add a kind to BaselineRaise, such as a TestCount bool set by a flag of lym gate baseline raise. RaiseBaselines then keeps the tier baselines for a count-only rise, and checkTestCounts honours only a count rise of the task."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/budgetrecord.go:156
    summary: The doc comments of budgetFindingPrefix (line 156) and BudgetLine (line 188) still say a budget finding is of time or of cost, and gateslot's doc.go:264 and the budget-only comments in landingshed, websterengine, weaverengine, webstercli, detachfixer and loomshed say the same, now that a test count finding is a third kind
    fix: "Reword budgetrecord.go:156 to \"of its time, its cost or its test count\". Reword budgetrecord.go:188 and the FindBudgetFindings comment near line 332 the same way, and also internal/gateslot/doc.go:264. In the doc comments and the webstercli help that describe a budget-only failure as time budget or cost baseline, add the test count. Find them with grep -rn 'time budget or' internal; they sit in landingshed, websterengine, weaverengine, webstercli, gatecli/detachfixer.go and loomshed/verifygate.go."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:346
    summary: "docs/overview.md still describes lym gate baseline raise only as the stated rise of test packages' cost, at line 346. Its gateslot entry at line 448 names only the cost baselines, though the verb now also lifts a test count finding and gateslot holds TestCountRise."
    fix: "At docs/overview.md:346 change the verb's description to \"the stated rise of test packages' cost or test count\". At line 448 add the test count findings to the gateslot entry, such as \"the test packages' cost baselines and the run record's test count findings\"."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/darn/darn-fragment-bug-entry.md:13
    summary: The bug-entry fragment says without condition that the gate fails a package whose tests outnumber the merge base's, while the count runs only for Go test packages in calls the cost ratchet judges, and the test-economy stencil qualifies the same rule with Where the gate counts tests
    fix: "In contracts/stencils/darn/darn-fragment-bug-entry.md line 13, open the sentence with the same qualifier the test-economy stencil uses, such as \"Where the gate counts tests, it fails a package whose tests outnumber the merge base's,\" and keep line 14 as it stands."
---

### [MEDIUM] Any two-argument `Run` call counts as a subtest

**Location:** `internal/testreach/testcounts.go:53`

**Issue:** The selector check `selector.Sel.Name == subtestCallName` with two arguments is the whole rule.
This repository's test files hold many two-argument `Run` calls that start no subtest.
A grep of `.Run(` receivers counts `gitexec.Run(` 65 times, and `gitexec.Run([]string{...}, worktree)` takes two arguments, as at `internal/impactset/targets.go:152`.
`shed.Run(`, `runner.Run(`, `lease.Run(` and `websterengine.Run(` appear too.
An assertion added to an existing test that makes one such call raises the package's count by one and fails the tier run.
That contradicts the record's "top-level test functions and subtests the static scan finds" and the diff's own texts, which say an added row or assertion counts nothing (`testreach/doc.go`, `budgetdoc.go`, `PATTERN-test-speed.md`, the test-economy stencil).
The test rows cover only `cmd.Run()` with no arguments.

### [MEDIUM] A moved or renamed package fails the count

**Location:** `internal/gatecli/testcounts.go#readTestCounts`

**Issue:** `parseChangedPaths` (`internal/impactset/derive.go:41-48`) keeps both paths of a rename, so `testFileSets` reads both directories in both trees.
`readTestCounts` then keys each count by head package with `base: baseCounts[pkg]` (`testcounts.go:104`).
For a package whose directory moved, that base count is 0 at the new import path.
The tests are unchanged, but the gate reports N tests past 0, and the way out is a raise that drops the package's cost baselines (see F5).

### [MEDIUM] Another task's rise lifts this task's count finding

**Location:** `internal/gatecli/testcounts.go:34`

**Issue:** `PackageBaselines.Holds` (`internal/gateslot/baseline.go:112-113`) is true for any holding `BaselineRaise` of the package, whatever its `Slug`.
`checkTestCounts` uses it, so while task A's rise of a package holds, task B can add top-level tests there with no finding and no stated reason, for up to `BaselineRaiseHold`.
For the cost ratchet, a shared hold follows from the shared baseline record.
The count's baseline, though, is each branch's own merge base, and the record wants each new test stated by the change that adds it.

### [MEDIUM] A count rise opens the cost ratchet until the landing

**Location:** `internal/gateslot/baseline.go#RaiseBaselines`

**Issue:** `RaiseBaselines` sets `b.Packages[pkg] = PackageBaseline{Raise: ...}`, which drops every tier baseline of the package.
Until the task lands, `Of` returns no baseline, so no cost finding can fire, and `SettleMeasurement` folds whatever the landing measured as the new baseline.
The record names the raise as the count's way out, and the change description owns the coupling under its design decisions.
The effect is that adding one sanctioned test also opens the package to unchecked cost growth.
That trade-off is the author's to settle, so it is filed as `decision`.

### [MEDIUM] Verify stop texts omit the test count

**Location:** `internal/verifytree/verify.go:179`

**Issue:** `TestCountFindingLine` uses the budget finding prefix, and `findingPackages` puts the package in the budget line.
So a verify gate whose only failure is a test count reaches `Result.BudgetOnly()` and stops through `BudgetStop` and `BudgetAdviceReturning`, as at `websterengine/verifygate.go:535` and in `landingshed` and `weaverengine`.
`BudgetStopLead` says "over their time budget or their cost baseline".
The advice sends the run to cut tests or raise "a cost".
Neither matches a count finding, whose own line asks for a row or an assertion.
The diff updated the gate's `budgetLineWayForward` but not this text, which is the one webster and the landing pass back to the writer.

### [LOW] Doc comments still describe budget findings as time or cost

**Location:** `internal/gateslot/budgetrecord.go:156`

**Issue:** The `budgetFindingPrefix` comment ("of its time or of its cost") and the `BudgetLine` comment (line 188, "of time or of cost") now leave out the third kind of line that shares the prefix.
`gateslot/doc.go:264` and the budget-only comments in the packages that read the budget line do the same.

### [LOW] overview.md still calls the raise a cost rise only

**Location:** `docs/overview.md:346`

**Issue:** The `gatecli` entry describes `lym gate baseline raise` as "the stated rise of test packages' cost".
The `gateslot` entry at line 448 names only the cost baselines.
The diff edits this file and changes the verb's help to cover a test count, which leaves these two lines stale.

### [LOW] Bug-entry fragment states the count without its condition

**Location:** `contracts/stencils/darn/darn-fragment-bug-entry.md:13`

**Issue:** "The gate fails a package whose tests outnumber the merge base's" is true only for Go test packages in calls the cost ratchet judges.
`checkTestCounts` returns early with the ratchet off or on a guard run, and `checkBudget` returns early with no package times.
The same fragment goes on to explain how the red-first check depends on the hub's language row.
The test-economy stencil states the same rule under "Where the gate counts tests", so the two texts disagree.

## Rejected

- No scope finding: every hunk traces to a Goal point or is forced by one, and the record's heddle clause has no shipped heddle entry to change (`lym heddle list` shows none holding test rules), as the change description says.
- A new package, with no directory at the merge base, getting a count finding is no defect: no test of that package covers its area, so the raise the record names is the sanctioned way forward.
- The `checkTestCounts` placement after `checkTimes` and before `checkCosts` is correct: a count finding sets exit 1, so `checkCosts` neither re-marks `budgetOnly` nor keeps a finalize measurement for a failed run.
- The `UnparsableTestFileIsAnErrorNamingIt` row's switch from `t.Fatalf` to `t.Errorf` loosens nothing: both assertions still run and still fail the test.
- The merge danger call (`two-way`, `gate`) holds: `test_count_findings` is an additive, `omitempty` record key, and older readers ignore it.
