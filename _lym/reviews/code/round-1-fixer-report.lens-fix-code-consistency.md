```yaml
lens: fix-code-consistency
outcome: reported
```

Lens fix-code-consistency: I reran each set-based finding's search in one call. F1, F3, F6, F8 and F9 are covered, and one twin of F7 was left stale.

**LOW — F7 twin left unchanged: the escalate verdict is still described as a parent-change conflict in code**
- Changed text: `contracts/specs/landing-fixer-report-spec.md`, whose escalate verdict and `## Conflict` section now say the fix needs a decision the record does not make.
- `internal/landingshed/fixerreport.go:20` still reads "FixerEscalate is the verdict of a fixer that found a parent change conflicting with a decision of the record."
- `internal/landingshed/fixerrun.go:516` still builds the halt reason "the fixer of %s found a parent change that conflicts with a decision of the record".
- Both describe the removed parent-align mode and now disagree with the spec the fix reworded. The reason string reaches the arbiter or orch, so a reader gets a premise the finalize-mode fixer cannot produce.
- Whether any test pins that reason string: not checked.

**Sets checked, no finding**
- F1: `CodePerchGate` has no match left outside `docs/research`, which holds measurement records.
- F5: `HaltFixerOverCaps` and `fixer-over-caps` have no match left. The remaining "over-cap fixer change" mentions are in `contracts/specs/llm-model-spec.md:159`, `contracts/stencils/stencils.go:42` and the recipe YAML comments. They describe Finalize's fix review of an over-cap change, which `HaltFixReviewRounds` and the overview still keep, so they are not stale.
- F6: no `aligned_tip` or `{{.aligned` remains in the contracts or stencils, and no `AlignedTip` remains in `fixer*.go`. The merge record's own `AlignedTip` is a separate field the dependency-await code uses.
- F3: `shed-recipe-spec.md:166` is the only place the three-row gate-element sentence appears.
- F8: the `darn-guards` row in `pattern/PATTERN-test-speed.md:64` now agrees with line 176 and with `docs/overview.md:1777`.
- F9: the "input file itself" sentence and the "Review input" heading no longer appear in `contracts`.

No throwaway repositories created.

Tool calls:
1. One Bash call combining the grep rerun for F1, F3, F5, F6, F7, F8 and F9. I made it to rerun each finding's own search, which my context lacked.
