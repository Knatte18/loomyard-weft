```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (lens fix-code-correctness).

no findings

What I stepped through:
- **`computeScope` targets branch:** its one caller is `run.go:114`, so the notice prints once per call. `--tier0-base` without `--gate` is refused earlier, so `request.gate` is set. The darn tree-scoped call has the shape the notice assumes (`keyCall` followed by targets), and `gateCall` returns before appending any flag to an empty command.
- **`scope.go` after the red check:** the only difference from the pre-fix commit is the F3 notice, so all the deliberately broken branches are restored.
- **New F2 rows:** the red-check output shows each of the five rows failing under broken code, and the tier1 gate passed with the code restored.
- **Doc claims about scope form and the ungated unlocked merge-in:** these match `tier0BaseScope`, `allScope` and the `mergeUnlocked`/`failAsCulprit` call sites.

Tool calls:
- grep for `computeScope(` callers and `darnTreeScope`, plus a read of `gateCall`: my context lacked the caller list, the darn call's rendering and the empty-command guard.
- `git diff fef889a3a..HEAD -- internal/gatecli/scope.go`: my context had the break and restore edits but no combined view confirming the restore.
