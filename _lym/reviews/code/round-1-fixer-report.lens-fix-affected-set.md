```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

I ran one search per finding.

- **F1:** the review named one test row, and the fix adds it. Its only set is the `runTiers` half of `guardTiers`, which has a single site at `scope.go:283`. The fixer's red-check shows the new row fails when that line is broken.
- **F2:** the only other site the search found is `webster-body-implementer.md:46`, which already reads "at a card gate or the batch gate". Line 78 points at the batch-gate section, and the rewritten rule at line 122 now covers both gates. No other stencil or spec under `contracts/` or `pattern/` carries the batch-only guard-fix wording.
- **F3:** the "whole-repository source scan that enforces one package's rule" bullet is gone from `pattern/`. The fslink reason survives at `pattern/PATTERN-lym-files.md:116`.

Calls made:
1. Ran one grep over `*.md` in `contracts` and `pattern` for the guard-fix wording, to rerun the F2 and F3 sets. My context held only the files the fixer read.
2. Ran one grep for `internal/fslink` and the scan wording in `pattern` and `contracts`, to confirm no leftover copy of the F3 bullet. My context lacked those greps.
