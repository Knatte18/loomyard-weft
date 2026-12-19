```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals behind F2 and F3, which the fixer carried out.

**F2:** no findings. In the engine's test diff, `tip` and `commitFileAt` are the only reads moved from `syncGit` rev-parse to `refAt`. No `tip` call expects an absent ref, and HEAD is never unborn after `commitFileAt` commits.

**F3:**

- **MEDIUM**, the `## Figures` table in `_lym/landing/summary.md` (`before (tier2 baseline) | after (tier1)`). The reviewer's first option, relabelling 7,037 and 3,391 as tier2 baselines, puts two different tiers in one before/after table.
  - **Misread:** the `internal/fabricengine` row reads as a 17% fall (7,037 to 5,831). The tier1-to-tier1 fall is 31% (8,418 to 5,831).
  - **Tiers differ:** the same section gives 8,418 as the tier1 before figure, 1,381 more than the tier2 one. A reader therefore sees two before figures for one package, and the table holds the one that does not compare.
  - **Better:** the reviewer's other option fixes this for `internal/fabricengine`: put tier1 8,418 in the before column. For `internal/fabriccli`, mark the tier1 before figure as not reported and give 3,391 only in prose, labelled tier2.

Tool calls:
- One `git diff` from the merge base over `internal/fabricengine/*_test.go`, filtered to the rev-parse and `refAt` lines. My context did not show which reads the change had moved to `refAt`.

No throwaway repositories created.
