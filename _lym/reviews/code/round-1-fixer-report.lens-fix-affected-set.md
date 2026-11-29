```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, checking that the fix covered every member of each finding's set.

Findings left unchecked: F3 (I did not rerun a search for per-frame reads; without a profile there is no set to measure against). I checked the F1, F2, F4, F5, F6 and F7 sets. F8 and F9 are single sites.

Findings:

- **MEDIUM**, `_lym/landing/summary.md`, "Design decisions", first bullet (F7's twin, left unchanged). It still says "Both answers are functions of the commits their refs name, so a cache keyed by those SHAs is never stale and needs no file watching or timeout." The fixer's new bullet further down says "A kept reading's machine can outlive a fabric config change until one of its two refs moves." The two contradict each other, and "never stale" is the claim F7 showed to be false. The `keptCodeTips` comment and `internal/fabricengine/doc.go` were qualified; this sentence was not.

Nothing else in the sets was missed:

- **`HeadContains` / `CommitContains`:** the callers in `pairteardown`, `battencli` and `StencilSource` keep the same contract. I saw no other `.go` or `.md` list of `gitrepo` read verbs that the grep could reach.
- **`MessageFilter`:** `lastTransitionCommit` is its only production use, and the new limited row covers that query shape.
- **`OriginCodeTip`:** the outside callers see no signature or behaviour change from this fix round.

Tool calls:

1. Grep for `HeadContains`, `CommitContains` and "function(s) of the commits" across `.go`, `.md` and `.yaml`: my context only had a `.go` search from before the change. The grep did not descend into `_lym`, so the summary finding rests on the copy of the file already in context plus the fixer's edits.
2. Grep for `MessageFilter`, `LogQuery{`, `lastTransitionCommit(`, `OriginCodeTip(` and the two read helpers: my context lacked the full list of callers and queries.
