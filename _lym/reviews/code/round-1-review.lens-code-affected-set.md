```yaml
lens: code-affected-set
outcome: reported
```

**Task:** review the code-affected-set lens. For each change, list what calls, reads, asserts or describes it, and flag any member the diff leaves wrong.

**Per change: the affected set, covered or not**

1. **`SettleMeasurement` signature** (new `commit` parameter), plus `Deps.SettleBaselines` and `loomcli.settleBaselines`.
   - The only production caller, `internal/loomcli/landingrecords.go:19`, is updated.
   - Test callers `baseline_test.go` and `budget_test.go` are updated.
   - `internal/testkit/envkit/envkit.go:93` holds the seam name only, so it is unaffected.
   - Covered.
2. **`recordLanding` hands the commit on.** Its callers are `finalize.go:740`, `finalize_queue.go:234` and `finalize_batch.go:984`. All three go through the changed function, and `deps.go`'s doc is updated. Covered.
3. **New `TierBaseline.LoweredBy` key, `lowered_by`.**
   - It is a tolerant JSON key with `omitempty`, so PATTERN-tolerant-records is met.
   - The sole-parsers writer list in `pattern/PATTERN-sole-parsers.md:44-45` is unchanged and still right.
   - `gateslot/doc.go` is updated.
   - `lym gate report` serializes the whole `TierBaseline` (`internal/gatecli/report.go:513`), so its `package_costs` output now carries `lowered_by`. The report's verb doc at `internal/gatecli/doc.go:915-918` names `raised_by` but not `lowered_by`. Not covered (F2).
4. **New `CostOverrun.LackedCommit` and the new wording of `CostFindingLine`.**
   - `budgetdoc.go` is updated.
   - The background at `pattern/PATTERN-test-speed.md:384-401` describes the cost finding and its ways forward. It still lists only cutting tests and `lym gate baseline raise`, with no word on a baseline naming its landing or on the merge way forward. Not covered (F1).
5. **`BudgetLine` signature and the new `baselines behind` clause.**
   - Callers: `budget.go` `printLine`, and the tests in `watchdogline_test.go`. Updated.
   - Parser `FindBudgetFindings` is updated.
   - The reader `detachfixer.go:160` `endedBudgetOnly` uses only `OthersStand`, so it is unaffected.
   - The reader `verifytree` `runAndRecord` is updated.
   - Covered.
6. **New `Result.BudgetBaselinesBehind`, and new wording in `BudgetStop` and `BudgetAdviceReturning`.** These consumers pick up the new wording through the shared functions:
   - `internal/loomshed/verifygate.go:388,392`
   - `internal/websterengine/verifygate.go:535`
   - `internal/weaverengine/strand.go:214`
   - `internal/webstercli/verify.go:108`, whose help text is updated
   - `internal/landingshed/verifygate.go:560,630`
   - `internal/shedadapters/burlerfix.go:559`, which matches on `BudgetStopLead`, and that is unchanged.

   One reader is left stale: the `verdict` doc comment at `internal/landingshed/verifygate.go:606` still says the budget-only reason names "the way forward of cutting their tests or stating a cost rise". That wording is now wrong when `BudgetBaselinesBehind` is set. Not covered (F3).
7. **Commit message.**
   - The one commit, 89365bd36, carries a `Root-Cause:` trailer that names the defect the diff removes: the baseline recorded no landing commit.
   - It has no `Pattern-Departure:` trailer, and none is needed, because the answer key allows merging and re-running.
   - The directive declares no PATTERN changes, so there is nothing to land.
   - Covered.
8. **Stencils.** A search of the `.md` files outside `docs/`, `_lym/`, `.lym/` and `.scratch/` finds cost-baseline wording only in `PATTERN.md` and `pattern/`, and no stencil. Nothing is left stale.

**Findings**

- **F1 — LOW, consistency.**
  - Location: `pattern/PATTERN-test-speed.md:384-401`.
  - The background for the cost ratchet still says a touched package's cost finding is answered only by cutting tests or by `lym gate baseline raise`. It never says that a baseline names the landing that set it, or that a branch lacking that landing is sent to merge its parent first. The rubric's "The repository's own rules" asks for the docs a change names to land in the same diff.
  - Evidence: `pattern/PATTERN-test-speed.md:384-401`, against the diff's `budgetdoc.go` hunk and its new `costMergeWayForward`.
- **F2 — LOW, consistency.**
  - Location: `internal/gatecli/doc.go:915-918`.
  - The `lym gate report` doc lists what `package_costs` holds, including `raised_by`, but omits `lowered_by`. The report now emits it, because it serializes the whole `gateslot.TierBaseline`.
  - Evidence: `internal/gatecli/report.go:513`, `Baseline *gateslot.TierBaseline`; `internal/gatecli/doc.go:918`.
- **F3 — LOW, consistency.**
  - Location: `internal/landingshed/verifygate.go:606`.
  - The `verdict` doc comment still says a budget-only halt names "the way forward of cutting their tests or stating a cost rise". `BudgetAdviceReturning` now returns the merge-the-parent way forward whenever `BudgetBaselinesBehind` is set.
  - Evidence: `internal/landingshed/verifygate.go:606,630`; `internal/verifytree/verify.go` `BudgetAdviceReturning`.

**Tool calls**

1. Grepped internal `.md` files, `docs/`, `pattern/`, `plugins/` and the Go test files for budget and cost-baseline wording, because the manifest held no doc, stencil or test readers of that wording.
2. Read `pattern/PATTERN-test-speed.md:378-404`, plus the burlerfix and stencil greps and the `raised_by` mentions in the gate docs, because the manifest held only grep hits from the test-speed background and lacked the burlerfix consumer.
3. Read `burlerfix.go:530-590`, `internal/gatecli/doc.go:905-930` and the sole-parsers lines, because these are consumers and docs one hop beyond the manifest.
4. Grepped the `TierBaseline` serialization in `report.go` and the stale `verdict` comment line, to confirm F2 and F3.

I created no throwaway repositories.
