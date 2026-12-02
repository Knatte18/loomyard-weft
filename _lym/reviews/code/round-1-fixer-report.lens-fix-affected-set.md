```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fixes for the orphan-definition findings (F6, F11) and the review-pair claims (F1) cover every site, not only the ones the review named.

No findings on F1. The first search shows no remaining claim that a review pair's records stay local.

**F6/F11 gaps.** Three other sites still define an orphan pair as one that "no board entry or batten record names". Each describes the same teardown, and none was updated.

- **LOW** `internal/pairteardown/leftover.go:2`: the file header says "an orphan pair no board entry or batten record names".
- **LOW** `internal/pairteardown/leftover.go:48`: the `RemoveOrphanPair` doc says the pair's slug "neither a board entry nor a batten record names".
- **LOW** `internal/pairteardown/doc.go:207` and `:214`: the doc says "a pair no board entry or batten run names". Line 214 says it leaves standing a pair whose slug a board entry or batten run names, with no mention of an open review pair.
- **LOW** `internal/dobbyengine/leftover.go:38`: the `LeftoverOrphan` comment says "neither a board entry nor a batten record names". The fixer updated this package's `doc.go` but not this twin in the same package.

Evidence for all four is the grep output above. The fixer changed `internal/dobbyengine/doc.go:176` and `pattern/PATTERN-pair-remote.md:78`, but none of these.

Calls made:
1. `grep -rniE` for orphan-definition phrasings across `.md` and `.go` files. My context did not hold these sites.
2. `grep -rniE` for "records stay local" and similar claims, plus `grep` for `prreview` in `docs` and `pattern`. I needed to see whether any stale claim survived. `docs/overview.md:312-313` only describes the packages, so it is fine.

I created no throwaway repositories.
