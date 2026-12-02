```yaml
lens: code-tests
outcome: reported
```

The code-tests lens is done: each behaviour the diff adds or changes, matched to the test row that would fail if it broke.

**Behaviour → test that pins it**

- **`gateslot.FindBudgetFindings`** (none, stand, neither word, no line, CRLF): pinned by `TestWatchdogLine` `Budget_*` rows in `internal/gateslot/watchdogline_test.go:93-96`.
- **`gateslot.WithoutBudgetLines`**: pinned by `TestWatchdogLine` at `internal/gateslot/watchdogline_test.go:109-112`.
- **`verifytree` `runAndRecord` setting `BudgetFindings` and `OtherFailuresStand`** (budget-only and mixed): pinned by `TestVerify_ReadsTheRunnerCrashAndTimeoutLines`, two new rows at `internal/verifytree/verify_crash_integration_test.go:278-279`.
- **`verifytree.RemovePass`** (drops one entry, keeps the others, the next `Verify` runs): pinned by `TestVerify_PerCommandRecord`, subtest "a removed pass…", at `internal/verifytree/verify_integration_test.go:310-325`. The no-entry no-op has no row; it is trivial, so this is no finding.
- **`Result.BudgetOnly`, `BudgetStop`, `BudgetAdvice`, `CarriedBudget`**: pinned indirectly through the site tests below.
- **Landing `check` and `verdict`, budget-only halt reason and mixed existing path**: pinned by `TestVerifyGate_CheckMapsVerifyResult` rows at `internal/landingshed/verifygate_test.go:507-519`.
- **Landing `recordFailure` skipping budget-only**: no assertion on the record for the budget-only row. The `staleRecord` check runs only on rows that set it. This single case is not critical, so it is no finding.
- **Landing `rerunTestFailure`**:
  - budget-only not rerun;
  - mixed whose tests pass alone halts with no drop;
  - mixed whose whole command passes halts and drops the entry;
  - mixed whose rerun fails again takes the existing path.
  
  All four are pinned by `TestVerifyGate_RerunsATestFailureOnce` at `internal/landingshed/verifygate_test.go:570-584`.
- **Landing `checkHead` and `headFailureReason` budget-only (the pr-review gate)**: none. `TestPRReview_Wait` has a runner-crash row (`internal/landingshed/prreview_wait_test.go:487`) but no budget-only row. This is a single non-critical case, so it is no finding.
- **Merge fixer gate-halt end on a budget-only turn**: pinned by `TestFixerRun_Outcomes` at `internal/landingshed/fixerrun_test.go:219-228`.
- **Parent-Align and Finalize `gateAndFix` halting on budget-only**: pinned through `check`'s halting flag (above). There is no site-level row, but the callers are one-line branches on that flag; no finding.
- **Queue-batch chain gate giving up on budget-only**: pinned by `TestFinalizeQueue_BisectsAFailedBatch`, subtest "ABudgetOnlyChainGate…", at `internal/loomcli/finalize_queue_integration_test.go:441-471`.
- **Queue-batch bisection prefix budget-only giving up** (`bisectBatch`'s new `case result.BudgetOnly()`): none. This is finding 1.
- **Webster verify gate**: budget-only on the first run, budget-only on the rerun, and mixed whose rerun passes (with the drop) are pinned by `TestVerifyGate_CrashOrBudgetFailsTerminalWithoutFixer` at `internal/websterengine/verifygate_test.go:406-411`. Mixed whose rerun fails again: none. This is finding 2.
- **Weaver plan-level verify**: budget-only, and mixed whose rerun passes with the drop, are pinned by `TestRun` budget rows at `internal/weaverengine/run_test.go:817-818`. Mixed whose rerun fails again: none. This is finding 2.
- **Weaver batch gate (`batchGateClosure`) Terminal on budget-only**: none. Single non-critical case, no finding.
- **`loomshed` row gate `Terminal: …BudgetOnly()`**: none. `TestVerifyFailureFindings` (`internal/loomshed/verifygate_test.go:524-535`) pins only the wording. Single non-critical case, no finding.
- **`webstercli` verify budget-only refusal**: none. Single non-critical case, no finding.
- **gatecli card fixer spawning none on budget-only, and its report dropping the line on mixed**: pinned by `TestRunWithFixer` "BudgetOnlyLineSpawnsNone" and "BudgetLineBesideAFailure…" at `internal/gatecli/cardfixer_test.go:391,409-420`.

**Findings**

1. **MEDIUM** · design · `internal/landingshed/finalize_batch.go:209` (`bisectBatch`, `case result.BudgetOnly()`)
   - No test reaches the bisection giving up on a budget-only prefix.
   - If that branch broke, it would fall to `default`: the run would be blamed through `SetOutcome(…OutcomeFailed…)` and sent to `failAsCulprit`'s fixer, or a prefix would land. That is wrong run state on another run's queue entry.
   - The new subtest at `internal/loomcli/finalize_queue_integration_test.go:441` covers only the chain gate. Its gate fails on any detached HEAD, so the chain gate gives up first and bisection is never entered.
   - Fix: add a row to the same test whose chain gate fails on a test (no budget line) and whose prefix gate prints a budget-only line, then assert no fixer, no failed outcome, and the leader landing alone.

2. **MEDIUM** · scope · `internal/websterengine/verifygate_test.go:406-411` and `internal/weaverengine/run_test.go:816-819`
   - The record's acceptance criterion says that at each of the landing verify, Webster's verify gate and Weaver's plan-level verify, a mixed result takes the existing path.
   - Only the landing verify has a row for a mixed result whose rerun fails again (`internal/landingshed/verifygate_test.go:582`).
   - Webster and Weaver have no row where a mixed first result is followed by a failed rerun that goes to a fixer with no drop.
   - Fix: add that row to `TestVerifyGate_CrashOrBudgetFailsTerminalWithoutFixer` (or the existing rerun test), and to the `TestRun` budget table.

3. **LOW** · consistency · `internal/verifytree/verify_crash_integration_test.go:287`
   - `wantBudgetOnly := tt.wantBudget != "" && !tt.wantOthersStand` repeats `BudgetOnly`'s own formula from `internal/verifytree/verify.go:164`, which makes it a tautological expectation.
   - Fix: add a literal `wantBudgetOnly bool` column, true on the "no other failure" row.

4. **NIT** · consistency · `internal/weaverengine/run_test.go:829-831`
   - `wantDropped = fx.verify.calls[:1]` takes the expected dropped command from the fake's recorded calls rather than a literal.
   - Fix: assert the literal gate call the fixture's `VerifyGate: "webster"` renders.

**Tool calls**

1. `grep` for test files naming budget fields, `checkHead` tests and weaver or webstercli budget tests: my context held only the diff's test hunks, not which other test files exist.
2. `grep` for the existing runner-crash and pr-review rows in landingshed, loomcli, webstercli and weaverengine tests: to find the analogue rows the budget case would extend.
3. `grep` for the crash rows and test names in `prreview_wait_test.go`, `finalize_verify_test.go` and `parentalign_fixer_test.go`: to confirm whether the pr-review, Finalize and Parent-Align sites have any budget row.

I created no throwaway repositories.
