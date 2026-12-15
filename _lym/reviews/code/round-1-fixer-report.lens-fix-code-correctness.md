```yaml
lens: fix-code-correctness
outcome: reported
```

The change set holds; I found one LOW issue.

**LOW — `internal/gatecli/run.go`, `withUncheckedWarning(result, warning)` applied after `retryTier`.**
- When `retryTier` reruns, the first attempt's log is saved through `recordFirst` before the warning is prepended. So the first attempt's saved log lacks the not-checked warning, and only the rerun's log has it.
- Case: the pre-run listing fails, attempt 1 fails on a shortage, and the tier is rerun. The first record's log looks like a checked run, which is the defect F1 reports, now left on the first-attempt record.
- The rerun record is right. The `recordFirst` callback at `run.go:692` writes `first.log` without the warning.
- A fix would call `withUncheckedWarning(first, warning)` inside `recordFirst`, or wrap the attempt closure in `withUncheckedWarning` so `retryTier` sees the warning on every attempt. The wrapped closure would also put the warning before the rerun line in the rerun log.
- This is narrow and only on the rerun path. Everywhere else I traced the changed signature and branches correctly.

What I traced:
- **`runTierChecked` with a failed pre-run listing:** it returns early on `!listed`, so the warning cannot be added twice. `runTier` prepends it once.
- **Call sites:** `untrackedFiles` has callers only at `farmroute.go:757`, `run.go:689` and `budget.go:404`. All three take three values and the package vets. The executor interface and `runTierChecked` signature are unchanged.
- **Test doubles:** `recordingExecutor` and `observingExecutor` ignore `before` and `listed`, and `localExecutor` is the only real implementation, so passing the warning around the attempt changes nothing for them.
- **Other result kinds:** a refusal or a farm fallback result gets the line prepended to its log, which does no harm.
- **Tests:** the fix added none, so no red-check applies. The rubric does not call for a test on a single case, and nothing guards the prepend. That is not a finding.

Throwaway repositories created: none.

Tool calls:
1. `grep "func (.*) attempt("` over `internal`, to find every `executor` implementation and check that none reads `listed` in a way the new warning would conflict with. My context did not show the implementers beyond `localExecutor`.
