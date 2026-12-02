---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/websterengine/verifygate.go:484
    summary: A mixed result whose failure names no test hands the Webster and Weaver cold verify fixers the log tail with the budget line in it, against the bound that a cold fixer gets only the test failures
    fix: "In internal/websterengine/verifygate.go, make the readOutput closure (line 484) return gateslot.WithoutBudgetLines of the log content it reads; gateslot is already imported there, and this covers every LogTail the gate writes (failTimedOut at 499, failHung at 508, the opaque failure at 656). In internal/weaverengine/verify.go runVerify, pass gateslot.WithoutBudgetLines(output) instead of output to failureReport (line 216), adding the github.com/Knatte18/loomyard/internal/gateslot import to verify.go; leave strand.go's batch gate call of failureReport as it is, since that report goes to the batch's own agent, which gets the finding like any failure. Add one row each to TestVerifyGate_CrashOrBudgetFailsTerminalWithoutFixer's neighbour rerun test in internal/websterengine/verifygate_test.go and to TestRun's budget table in internal/weaverengine/run_test.go: a mixed first result whose rerun fails again with a log holding only an opaque failure plus a budget line, asserting the fixer's report LogTail holds no line opening `budget findings: `. Then correct the claim in _lym/landing/summary.md under Design decisions that Webster's and Weaver's fixers read parsed test failures alone, to say their report's log tail leaves the budget line out."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/finalize_queue_integration_test.go:441
    summary: No test reaches bisectBatch giving up the batch on a budget-only prefix; a break there would set a failed outcome on another run's queue entry and spawn a fixer
    fix: "Add a second subtest to TestFinalizeQueue_BisectsAFailedBatch beside ABudgetOnlyChainGateGivesUpTheBatchWithNoBisectionOrFixerAndTheLeaderLandsAlone, built the same way (newQueueHub with one, two, three; q.headGate; q.leader; spentFixerSeats). Its gate, on a detached HEAD, prints a plain failure and exits 1 when three.txt exists (the whole chain), and cats the budget-only line and exits 1 when it does not (the bisection's first prefix, holding one alone). Assert no fixer run, no outcome on two and three, the leader alone landed, and three gate runs recorded: the chain, the prefix, then the leader on its branch. Unverified: that the plain failure the script prints is not one rerunTestFailure reruns, which holds when its log lists no tier and guard runs."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/webstercli/verify.go:7
    summary: The file header and the verb's Long help of lym webster verify describe the dirty, failing, config and unjudged refusals but not the new budget-only one
    fix: "Add one sentence to the file header after line 8 and one to the Long help after its unjudged paragraph (around line 44): a command whose only failures are test packages over their time budget is refused, naming those packages under findings.budget_findings, and its way forward is to send the run back to cut those packages' tests."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: The blast radius names landing, but a wrong budget-only verdict also halts Webster's and Weaver's gates, the darn and burler row gates, lym webster verify and the agent gate call's card fixer
    fix: "Change the **Blast radius:** line in _lym/landing/summary.md from `landing` to `gates`, the one word covering every verify gate site the diff changes."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/verifytree/verify_crash_integration_test.go:287
    summary: The expected BudgetOnly value is computed with BudgetOnly's own formula, so that assertion checks nothing
    fix: "Add a literal wantBudgetOnly bool column to the table in TestVerify_ReadsTheRunnerCrashAndTimeoutLines, true on the `a budget line with no other failure` row and false elsewhere, and compare res.BudgetOnly() with it in place of the computed wantBudgetOnly."
---

### [BLOCKING] Webster's and Weaver's cold fixers get the budget line through the log tail

**Location:** `internal/websterengine/verifygate.go:484`, and `internal/weaverengine/verify.go:216`

**Issue:** D4 bounds the carry of a mixed result: "A cold fixer handed a mixed result gets only the test failures, never a budget finding."
When the failure beside the budget findings names no test, such as a build error or a non-Go failure, `runplan.ParseVerifyRun` yields one opaque failure.
Both engines then write `runplan.LogTail(output)` into the verify fixer's report (`internal/websterengine/verifygate.go:652-657`, `internal/weaverengine/strand.go:186-191`).
That tail is the log's last 4096 bytes (`internal/runplan/verifyreport.go:143-151`), where the gate's closing budget line sits.
The diff strips the line only on the gatecli card-fixer path (`internal/gatecli/detachfixer.go:218`).
The change description claims both engines' fixers read only parsed test failures, which this path contradicts.

### [MEDIUM] The bisection's budget-only give-up has no test

**Location:** `internal/loomcli/finalize_queue_integration_test.go:441`

**Issue:** The new subtest's gate fails on any detached HEAD, so the chain gate gives the batch up before `bisectBatch` runs.
The new `case result.BudgetOnly()` in `bisectBatch` (`internal/landingshed/finalize_batch.go:209`) is reached by no test.
Were it to break, the prefix would fall to `default`, and a run whose own touched set was never judged would get `OutcomeFailed` and the fixer: wrong run state on another run's queue entry.

### [LOW] `lym webster verify` docs omit the budget-only refusal

**Location:** `internal/webstercli/verify.go:7`

**Issue:** The new branch at `internal/webstercli/verify.go:95-99` returns an error envelope for a budget-only result.
The file header (lines 1-8) and the Long help (lines 36-44) still list only the dirty, failing, config and unjudged outcomes.

### [LOW] Blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md#Merge danger`

**Issue:** The diff changes verdicts at Webster's verify gate, Weaver's plan-level verify and batch gate, the loomshed row gates, `lym webster verify` and the gatecli card fixer, besides the landing rows.
A wrong `BudgetOnly` halts any of them, so `landing` names less than the diff can break.
The `two-way` door holds: the renamed `gate-halt` fixer end reaches only a log line (`internal/landingshed/fixerrun.go:208`), and `RemovePass` drops a cache entry that the next `Verify` rebuilds.

### [LOW] Tautological budget-only expectation

**Location:** `internal/verifytree/verify_crash_integration_test.go:287`

**Issue:** `wantBudgetOnly := tt.wantBudget != "" && !tt.wantOthersStand` repeats `BudgetOnly`'s formula at `internal/verifytree/verify.go:164`, so a wrong formula passes the test by construction.

## Rejected

- code-tests finding 2, no Webster or Weaver row for a mixed result whose rerun fails again: that path is the existing failed-rerun path, unchanged by the diff and held by the existing rerun tests; the rubric makes a missing single-case test no finding.
- code-tests finding 4, `wantDropped` taken from the fake's recorded calls: the assertion pins that the dropped command equals the command the verify ran, an observed value rather than the code's own formula.
- code-correctness finding 2, an empty package list making `endedBudgetOnly` and `verifytree` disagree: the gate prints the budget line only for a result holding a package over budget, so the empty list is a state the internal renderer never produces.
