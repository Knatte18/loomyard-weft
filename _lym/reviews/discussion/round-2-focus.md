---
round: 2
exclude_lenses: []
focus:
  - "In `_lym/discussion/decision-record.md` D4, check that a budget-only gate result halts at every site that today reruns, bisects or hands a failure to a fixer: Webster's end-gate whole rerun (`internal/websterengine/verifygate.go`), Weaver's plan-level verify rerun and verify fixer (`internal/weaverengine/verify.go`), the landing flaky rerun (`internal/landingshed/verifygate.go`), and the queue-batch Finalize's bisection and fixer (`internal/landingshed/finalize_batch.go`). Settle whether the record names a mechanism those callers read, not one function that reruns nothing."
  - "In D4, check what happens to a gate result that holds both a budget finding and a test failure: whether the landing flaky rerun of the failed tests can clear the budget finding, and whether a cold fixer can receive it."
  - "In D3 and D5, check that the touched set and the `finalize` key's whole-tree premise match what the gate computes: the `diff` scope adds dependents, and Finalize narrows its call with `--diff` or `--tier0-base`, which skips unmatched `//lym:watch` tests. Settle whether any package can be charged or reported droppable from a measurement that did not run its full tests."
  - "In D3, check the verdict of a budget re-run in which a test fails, and the re-run's route through the tier's existing shortage, crash and memory-pressure reruns and the farm's local fallback (`internal/gatecli/tierrun.go`, `internal/gatecli/farmroute.go`)."
---

Focus targets the design-class findings of round 1.
No lens is excluded: every lens that ran either raised a design finding or covers an area the round-1 fixes change.
