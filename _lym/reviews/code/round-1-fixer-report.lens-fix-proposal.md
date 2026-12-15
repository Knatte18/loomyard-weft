```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's F2, F3, F4 and F5 proposals, which the fixer applied as written.

**MEDIUM** — `internal/patternlint/lint.go`, `mergedBytes`, the new `own := min(len(before), len(atFork)+len(after)-len(atParent))`.
- **Summary:** the formula reads parent text the resolution dropped as branch text the resolution cut, so the lint under-charges the branch.
- **Case:** take sizes relative to the fork's size F, with the line at F+200.
  - The branch adds 250, so `before` = F+250, and the parent adds 150, so `atParent` = F+150.
  - The resolution takes the branch's side whole and drops all of the parent's 150 bytes, so `after` = F+250.
  - The new formula gives `own` = min(F+250, F + (F+250) − (F+150)) = F+100.
  - `excess` = max(0, F+100 − (F+200)) = 0, so `mergedBytes` returns `len(after)` = F+250.
  - The branch's limit is then F+250, and the branch sits 50 over the line.
  - The old code took `excess` = 50 and returned F+200, so the lint charged those 50 bytes.
- **Why it is wrong:** the merge cut none of the branch's own text, so those 50 bytes should still be charged. The formula cannot tell a cut of branch text from a drop of parent text, since both lower `after`.
- **Evidence:** the arithmetic above is from the code in context, not a run. The reviewer's own example (the resolution cuts the branch's excess) is the other side of the same ambiguity.
- **Test gap:** no `lintStepParentMerge` row builds a resolved conflict, so no test pins either reading.

**No findings:**
- **F3:** the two added lines state the measure and match the `pattern-headroom` bullet's wording.
- **F4:** the `TestHeadroom` row `a merge left it past the hard cap` asserts the clamp with an exact finding. Removing `min(mergedBytes, MaxOverviewBytes)` would make that row's limit MaxOverviewBytes+30 and drop the expected finding, so the row would fail. The `pattern` import is still used by `lintTwoSidedOverview`, so the deleted row breaks no import.
- **F5:** the added sentence matches the claim at line 70 and breaks nothing else.

Tool calls made: none, since my context held everything I needed. I created no throwaway repository.
