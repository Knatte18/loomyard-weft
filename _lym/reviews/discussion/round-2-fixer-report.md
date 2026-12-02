---
dispositions:
  - id: F13
    disposition: fixed-differently
    reason: "Carried out as proposed except in two places. First, the record does not say the landing rerun never runs the budget check. `rerunTestFailure` falls back to the whole verify command when the log names no failed tests or `FailedTestsCall` fails (internal/landingshed/verifygate.go:398-406), so the entry drop also covers the landing verify on that fallback. Second, the proposed Webster row, a resume after the halt runs the gate again, cannot be shown in Webster's existing test: its fake `verify` seam keeps no verified-tree record (internal/websterengine/verifygate_test.go:78-85). The criterion now puts the run-instead-of-skip assertion in `verifytree.Verify`'s broad test and asserts the drop through each site's seam."
---

# Round 2 fixer report

## Changes

- F13 (fixed differently), `_lym/discussion/decision-record.md`:
  - D2 now says a package that failed or was killed in the first run is not checked, and that a package over its budget keeps its finding when a test fails in D3's re-run.
  - D4 replaces the budget-only flag with `verifytree.Result.BudgetFindings`. It is read from a budget line the gate prints for every result that holds a budget finding. The line states whether any other failure stands beside the findings, and budget-only is defined from it. Callers branch on budget-only.
  - D4's Bound states the mixed-result mechanism. The landing verify's `rerunTestFailure`, Webster's end-gate rerun and Weaver's plan-level verify rerun each read `BudgetFindings` off the first result. On a rerun pass, each returns a budget-only result on the first result's log, and that result halts.
  - D4's Bound also states the resume guard. A site whose rerun was the whole verify command drops that command's verified-tree entry through a new `verifytree` call before it halts. This applies to Webster and Weaver always, and to landing on its whole-command fallback. I confirmed that `verifytree` has no such call today: `withPass` and `writeRecord` are its only record writers (internal/verifytree/verify.go:154, 628).
  - The D4 acceptance criterion:
    - `Verify` sets `BudgetFindings` on budget-only and on mixed results.
    - After the drop call, the next `Verify` on the same tree runs instead of skipping.
    - At all three sites, a mixed result's rerun pass returns a budget-only result that halts.
    - The halt drops the entry through the site's seam at Webster, at Weaver, and at landing on its whole-command fallback.
- Self-check follow-ups, same file:
  - The Bound no longer says "nothing else changes". It now names the mixed-result carry as the one other change.
  - The landing rerun is described as running the failed tests alone when the log names them, and the whole command otherwise.

## Self-check

- fix-consistency, LOW, Bound's "nothing else changes" contradicts the new entry drop: fixed.
- fix-consistency, LOW, Weaver's resume half has no criterion: fixed. The criterion asserts the drop at Weaver too.
- fix-claims and fix-proposal (merged), MEDIUM, the landing rerun falls back to the whole command and was given no entry drop: fixed. The Bound and the criterion now cover the fallback.
- fix-way-forward, MEDIUM, Webster's fake seam cannot show a resume running again: fixed. The run-instead-of-skip row moved to `verifytree.Verify`'s broad test, and the sites assert the drop through their seam.

## Disputed

None.

## Deferred

None.

## Rulings

None.
