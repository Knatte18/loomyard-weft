```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the F2–F5 change set for stale siblings and twins (lens fix-code-consistency).

Findings:

1. **LOW** — `internal/patternlint/doc.go:15`, the package doc under `# Merges of the parent`.
   - It says "and so are the bytes the branch was over its limit before it".
   - F2 changed this behaviour in `internal/patternlint/lint.go`. Only the excess the merge still holds is charged now, and `Base.MergedBytes` and `mergedBytes` were updated to say so.
   - The package doc's twin sentence still states the old rule. It is the same claim as the `mergedBytes` comment, one level up.
   - Evidence: `doc.go:15` against `lint.go:31` and `lint.go:79`.
   - Suggested edit: "…and so are the bytes the branch was over its limit before it that the merge still holds."

2. Checked, no finding:
   - The `AMergePastTheHardCap` and "merge past the hard cap" references. No file outside `_lym` records and `.git` holds either, so F4 left no stale reference.
   - The "headroom lint … HEAD" wording (F5). The two other doc sites (`internal/shedrecipe/entries_gate.go:57` and `:177`, `internal/shedrecipe/recipe.go:129`) speak of the base only, not of reading HEAD, so they stay true.
   - The `pattern-card-headroom` spec bullet (F3). I did not search for sibling spec sites that mention the card measure.

Findings whose set I left unchecked: F3. I did not search the other docs that describe the card check, such as `internal/pattern` doc comments. F1 is a decision finding and out of the fixer's scope.

Tool calls:
- A grep for "before that merge", "before the merge", "over its limit" and "pre-merge" across the Go and markdown files. My context lacked the set of sites that repeat the F2 rule.
- A read of `internal/patternlint/doc.go`. My context lacked the file.
- A grep for "headroom lint" and `patternlint.Lint` across the Go files. My context lacked the set of sites that repeat the F5 wording.
- The same first grep also covered the F4 search, for `AMergePastTheHardCap` across the repository.

No throwaway repository created.
