---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/runlog.go#leakedOutsideAnyTest
    summary: A package failed outside any test counts as leaked when any one of its output lines is a leak line, whatever else they hold, though the board entry and the diff's docs ask for a leak as the only package-level cause.
    fix: "In internal/gateslot/runlog.go, change leakedOutsideAnyTest to return true only when at least one of the package's 4-space-indented lines satisfies IsLeakedProcessLine and every other such line is one that fails nothing: a go `exit status N` line, the hidden-count line (ReportCutPrefix with HiddenLinesMid), tmuxkit's `tmuxkit: machine finding, this package is not failed for it:` line and its `tmuxkit: remove run directory` note. Name each accepted opening as a constant beside leakedProcessOpen. Any other line, such as a race report, a socket finding, a git-entry finding or TestMain output, makes it return false. In internal/gateslot/failedtests_test.go, change the TestTierRunFailures row \"a package that failed outside any test by leaving a process running is listed\" so its extra line is `    exit status 1` in place of `    stray output`, and add a row whose leak line follows `    WARNING: DATA RACE` that expects nil, false. Unverified: that the go test -json output of a real leaked-package failure holds no line beyond these. Read one recorded gate log of such a failure, or the counter's package lines for one, before fixing the accepted set."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/finalize.go#gateAndFix
    summary: repairedEarlier is rec.Judged != "", but nothing clears Judged when the fixer later spends turns on the new failure, so a resume after such a spent halt says the attempts went to an earlier, since repaired failure.
    fix: "Record how many attempts the let-through change had spent, and set repairedEarlier only when no turn was charged after it. In internal/landingshed/fixerattempts.go, add to FixerAttempts a field `JudgedSpent int` with JSON key `judged_spent,omitempty`, documented as the Spent count when Judged was last set. In finalize.go's judgeFixerChange, the letThrough closure sets rec.JudgedSpent = rec.Spent beside rec.Judged = head. rebaseAfterParentMerge leaves JudgedSpent as it is. In gateAndFix (finalize.go) and failAsCulprit (finalize_batch.go), set gate.repairedEarlier = rec.Judged != \"\" && rec.Spent == rec.JudgedSpent. This leaves Judged and its readers (returningFromFixer, rebaseAfterParentMerge and mergeAndGate's rebase) unchanged. Add to TestFinalize_GateAndFixer a row seeding Spent above JudgedSpent with Judged set and a failing gate, asserting that the reason says `still fails` and not `on an earlier failure`."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/fixerrun.go#causeAndWayForward
    summary: Judged is also set when the fixer committed nothing and the gate then passed on the same head, so the halt can say the earlier failure was repaired by a fixer change that does not exist.
    fix: "In internal/landingshed/fixerrun.go's causeAndWayForward, change the repairedEarlier clause from \" on an earlier failure, since repaired by its change the landing let through,\" to \" on an earlier failure, which has since passed,\". Change the matching doc lines to match: the repairedEarlier field comment, the gateAndFix doc comment in finalize.go and internal/landingshed/doc.go (\"Its halt says the attempts went to an earlier failure, since repaired.\"). Update the expected substring in finalize_gate_test.go's subtest \"a spent entry failing after a parent merge onto its let-through change...\" to the new wording."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/gateslot/failedtests_test.go#TestRerunTargets
    summary: TestRerunTargets is a narrow test over the same reader as TestFailedTests. Its no-leak row and its closing FailedTests assertion repeat that broad table's coverage.
    fix: "In internal/gateslot/failedtests_test.go, fold TestRerunTargets into TestFailedTests. Give TestFailedTests's case struct a second expected pair, wantRerun []FailedTest and wantRerunOK bool, and check both FailedTests and RerunTargets in its loop. Add only the rows RerunTargets reads differently: the tier0 failed test with the tier1 leaked package, the leak line past the report's cut, and the leak under a vet run. For every other row, set the second pair equal to the first. Then delete TestRerunTargets, along with its closing FailedTests(leaked) assertion, which the leaked-package row's first pair now holds. The existing row \"a failure outside any test names none\" covers the no-leak case for both functions."
---

### [MEDIUM] Leak recognition accepts a leak line beside any other package-level cause

**Location:** `internal/gateslot/runlog.go#leakedOutsideAnyTest`

**Issue:** The function returns true as soon as any line under the package's `failed outside any test` header is a leak line.
The counter keeps every package-level output line except status lines (`internal/gatecli/counters.go` `observePackageOutcome`, `isStatusLine`).
So a race report outside any test, a tmuxkit socket finding (`tmuxkit.go` `afterRun` → `checkSockets`) or git-entry finding, or other TestMain output next to a leak line all take the rerun.
A passing rerun then records the package as flaky.
The board entry asks for a failure "whose only package-level cause is a leaked process".
The diff's own docs say the same: `verifygate.go` "unless its only failure there is a process its tests left running", and `landingshed/doc.go` "only when its one failure there is a process its tests left running".
The `TestTierRunFailures` row with `"    stray output"` beside the leak line pins the looser reading.
Within the range the code checks, the failure modes fall the safe way.
A leak line hidden by `failureShownLines` or below the report's cut gives no rerun, and the 300-byte `capLine` never reaches the prefix or the mid-marker.

### [MEDIUM] The spent halt claims an earlier repaired failure after the fixer spent turns on the current one

**Location:** `internal/landingshed/finalize.go#gateAndFix`, and `internal/landingshed/finalize_batch.go#failAsCulprit`

**Issue:** Only `letThrough` and `rebaseAfterParentMerge` write `Judged`.
`chargeTurn` increments `Spent` and leaves `Judged` alone.
Sequence: the fixer repairs failure A and `Judged` is set. The parent moves, and the merge rebases `Baseline` and `Judged` to the merged head. The gate fails on B with turns left, and `runFixer` spends them on B. It halts through `endSpent(outcome.spent)` with `repairedEarlier` false, which is correct.
On `lym loom resume`, `gateAndFix` finds `Spent >= cap` with `Judged` still set and a failing gate.
It halts saying the fixer spent every attempt "on an earlier failure, since repaired by its change the landing let through".
The field's own doc says "no fixer turn ran on the failure the gate shows now", and that is false here.
The board entry asks for this wording only "when that is the case".

### [LOW] "Repaired by its change" when no fixer change exists

**Location:** `internal/landingshed/fixerrun.go#causeAndWayForward`

**Issue:** `judgeFixerChange` lets the change through with `Judged = head` when `Baseline == head`.
That happens when the fixer ran but committed nothing and the gate then passed on the same head.
A later spent halt over such a record says the earlier failure was repaired by a change the landing let through, though the fixer made no change.

### [LOW] TestRerunTargets is a narrow test the broad TestFailedTests table could hold

**Location:** `internal/gateslot/failedtests_test.go#TestRerunTargets`

**Issue:** `FailedTests` and `RerunTargets` are both thin wrappers over `failedTargets`.
`TestRerunTargets`'s row "a package failed outside any test with no leaked process names none" repeats `TestFailedTests`'s row "a failure outside any test names none" through that shared reader.
Its closing `FailedTests(leaked)` assertion is another `TestFailedTests` row.

## Rejected

- The leak-line format lives in two places, `tmuxkit.go`'s `Fprintf` and `gateslot`'s `leakedProcessOpen`/`leakedProcessMid`. This was weighed against PATTERN-code-conventions' named-constant rule and rejected: the rule governs names and paths, not a message format, and the diff binds the two copies with a contract assertion in `TestAfterRun_LeftoverProcesses`.
- Merge danger `two-way` with blast radius `landing`: rejected as a finding. The diff changes no record or board format another binary reads, no config meaning, no deletion and no outward push. Its shared surface outside Finalize is `FailedTestsCall`, whose output for named tests is byte-identical, so loomshed's darn rerun is unaffected, and `TierRunFailures`, whose one caller is `landingshed`'s `rerunTestFailure`.
- The refill decision: no finding. The diff decides no refill, the code leaves that path unchanged, and `landingshed/doc.go` and the `gateAndFix` doc comment state it. `PATTERN-gate-slot.md`'s Finalize bullet ("whose report lists tier and guard runs alone reruns once") stays true, because a leak line sits under a tier run.
- `endSpent`'s clause: no finding. `Baseline..HEAD` is empty right after `rebaseAfterParentMerge`, and the clause is then left out as the entry allows. A non-empty range after later commits names fixer, parent or operator commits alike, as it did before this diff.
- The change description's claims each hold against the diff, including "`FailedTests` is unchanged" and the two `repairedEarlier` paths.
