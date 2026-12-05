```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the F1 fix change set for code correctness (the fix-code-correctness lens).

**1. BLOCKING: a failed local build during the budget re-run now lets the call exit 0.**
- **Changed text:** the `judgeBudget` void branch in `internal/gatecli/budget.go` (`rerun.farmUnconfirmed` gives a notice and no finding), together with `farmUnconfirmedCause` in `rerunOnFarm`. It also contradicts the summary and doc wording that only the finding is replaced.
- **Concrete input:** a shared-build tier passes on the farm, its touched package is over budget, the farm refuses the follow-up run, and `rerunOnLocalSlots` calls `runBuild`, which fails or times out.
- **Steps:**
  - `runBuild` appends to `e.failed` and sets `buildFailure` and `buildExit` (`build.go:93-95`).
  - It returns the cause "the build on this machine failed", which opens with the marker, so no finding is filed and the tier result keeps `ExitCode` 0.
  - The call's exit code is `failed.code`, built only from each `runEnd` through `failed.addRun(run, end)` (`run.go`, the plan loop and `code := failed.code`).
  - `e.failed` feeds only `printReport`, which prints text.
- **Result:** unless a later `SharedBuild` tier exists to be `reportBlocked`, or a lint fails, the call prints a failure report naming a failed build and exits 0.
- **Before this fix:** the surviving finding set the exit code to 1.
- **Also:** the tier's pass goes to the green record (`end.code == 0` leads to `recordPass`).
- **Review's claim:** the review's statement that "the call fails on it" because of `e.failed` is false for the exit code. By contrast, `rerunAfterFarm` reports a failed build through `reportBlocked`, which returns `buildExit`.
- **Tests:** none of the new rows takes the failed-build path.
- **Fix direction:** a failed local build must still fail the tier or call with the build's exit code, while still filing no budget finding. Add a row for it, since the break lets a failed build pass.

**2. LOW: the unconfirmed pass is carried.**
- **Changed text:** the same void branch.
- **What happens:** the tier now ends with code 0, so `runGreenAware` records it green (`end.code == 0 && !end.halt && !end.toolSkipped`). A later call on the unchanged tree carries it and never measures the over-budget package again. Before the fix, the finding prevented the carry.
- **Judgment for the fixer:** the ruling asks only for a notice instead of a finding. Whether such a pass should be carried is a consequence to weigh.

**Other paths checked, no finding:**
- **Cancellation during the local acquire:** it now yields a notice, but `end.halt` still makes the call exit non-zero through `haltExitCode`.
- **Local attempt refusal:** it now maps to the marker cause, and row 3 covers it.
- **Local acquire failure:** row 2 covers it.
- **Marker prefix:** no cause from `rerunInSlots` or from the farm follow-up's own voids opens with it.
- **`BudgetNotice` readers:** the `report.go` reader filters on the droppable kind, so the new kind does not affect it.

I created no throwaway repositories.

Tool calls:
- `grep` for `e.failed`, `buildExit` and halt uses in `internal/gatecli`: my context lacked how `e.failed` reaches the exit code.
- `sed` of `run.go` lines 195-320 and 560-600: my context lacked the plan loop, the exit-code derivation and `printReport`.
