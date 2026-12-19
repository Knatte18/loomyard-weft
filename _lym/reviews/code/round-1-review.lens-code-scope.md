```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the board entry's goal points and report what is untraced or unbuilt.

**Decisions.** The answer key is the decision record alone. Its `## Goal` holds the board entry, and the record has no `Added after Discussion` entries.

- **G1.** Before the cost-baseline check fails a package, `internal/gatecli/ratchet.go` checks whether the branch lacks the parent commit that set that baseline.
- **G2.** If the branch lacks it, the gate either merges the parent branch and re-runs, or judges the package against the baseline the merge base held, and names that in the gate line.
- **G3.** The hand-back's way forward names the merge, not cutting tests or raising the baseline.

**Changes, each mapped to a decision**

- **C1.** A baseline records the landing that set it: `TierBaseline.LoweredBy`, the `commit` parameter on `SettleMeasurement` and `foldPackage`, and `judgedCounts` (`internal/gateslot/baseline.go`). The commit reaches it through `Deps.SettleBaselines(commit, landed)` (`internal/landingshed/deps.go`), `recordLanding` with its `headErr` (`internal/landingshed/finalize_record.go`) and `settleBaselines` (`internal/loomcli/landingrecords.go`).
  - Forced by G1: without a recorded commit there is no "commit that set that baseline" to check.
- **C2.** `lackedBaselineCommit` and `lacksCommit` in `internal/gatecli/ratchet.go`, the `commitsLacked` field on `execution` (`run.go`), and `CostOverrun.LackedCommit` (`budgetrecord.go`).
  - Traces to G1.
- **C3.** Naming in the gate line:
  - `CostFindingLine` names the lacked commit and switches to `costMergeWayForward`.
  - `BudgetLine` gains the `baselines behind` clause, which `FindBudgetFindings` parses into `BudgetLineFacts.BaselinesBehind`.
  - `budgetRuns.baselinesBehind`, `runEnd.baselinesBehind` and `findingPackages` carry the packages; `report()`'s loop moved into `findingPackages`.
  - Traces to G2's "name that in the gate line"; the plumbing is forced by it.
- **C4.** The hand-back:
  - `Result.BudgetBaselinesBehind` and its fill in `runAndRecord`.
  - `BudgetStop` names the packages behind.
  - `BudgetAdviceReturning`, and through it `BudgetAdvice`, names the merge.
  - `budgetLineWayForward` names the merge first.
  - The `webstercli/verify.go` help text.
  - Traces to G3.
- **C5.** The doc comments in `internal/gatecli/budgetdoc.go`, `internal/gateslot/doc.go` and `internal/verifytree/doc.go`.
  - Forced by C1 to C4.
- **C6.** The tests: the new `TestBudgetJudgment` row, the new `LoweredBy` subtest in `TestPackageBaselines`, the new `TestWatchdogLine` row, and the signature updates in existing call sites.
  - Forced by C1 to C4.
- No change lacks a decision, so there is no unrequested scope.

**Decisions, each mapped to changes**

- **G1:** built by C1 and C2.
- **G2:** only its naming half is built, by C3. Neither alternative, merge-and-re-run or judging against the merge base's baseline, is built by any change.
- **G3:** built by C4.

**Findings**

1. **BLOCKING · scope · `internal/gatecli/ratchet.go:261-266` (`checkCosts`)**
   - **Summary:** G2's required action is not built. When the branch lacks the landing, the gate neither merges the parent and re-runs nor judges against the merge base's baseline. The finding still fails the run exactly as before. It only gains `LackedCommit` and a different way-forward text.
   - **Evidence:**
     - `ratchet.go:265`: `LackedCommit` is set and the finding is appended to `CostFindings` regardless.
     - `ratchet.go:270-273`: the run fails as budget-only.
     - The decision record's `## Change`: "If it does, either merge the parent branch and re-run, or judge the package against the baseline the merge base held".
     - Commit 89365bd36 has no `Pattern-Departure:` trailer.
     - The record has no ruling accepting a narrower change.
   - **Change description:** `_lym/landing/summary.md` says under Design decisions "The change merges the parent branch rather than judging against the baseline the merge base held". The diff bears this out for no code path: nothing in the range merges anything. That claim describes the advice text, not a behaviour.
   - **Fix:** build one alternative.
     - (a) The verify site that hands back a budget-only result with `BudgetBaselinesBehind` set merges the parent branch and re-runs the verify, as the landing site already does before its gate.
     - (b) The baseline record keeps the value each landing set, so a branch lacking the landing is judged against the value its merge base held.
     - If neither is feasible, the deviation needs a parent ruling (`lym loom decision rule`) rather than a silent narrowing. The summary's Design-decisions line is then corrected to say the gate names the merge and does not perform it.

No tool calls made; no throwaway repositories created.
