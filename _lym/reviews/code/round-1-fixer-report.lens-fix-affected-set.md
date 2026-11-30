```yaml
lens: fix-affected-set
outcome: reported
```

Task: the fix-affected-set lens, rerunning the searches behind the findings that cover a set.

**Findings left unchecked:** none.

**No findings.**
- **F10:** no other help, doc, recipe or stencil text I searched still lists the capture or defer rows without `Dependency-Await`.
- **F1 and F2:** the other writer of the plan-ahead record, `ClearParkMark`, only settles or unparks. A settled record never reads `Realigned` or `RealignOverCap`.
- **F9:** `RealignProposal.Failure` and `AheadAlignOutcome` have no consumer outside the changed files, apart from the zero-value stub in `internal/testkit/envkit/envkit.go`.
- **F4, F6, F11, F12 and F14:** I checked each named path against the new rows in context, and all are covered.

Outside this lens, not counted as a finding: a crash between `MergeParent` writing the merge record and the merged-tip mark would likely make the re-merge record a `TaskBase` equal to the merged tip. That gives an empty range that the new F8 refusal does not catch. The fix did not introduce this, and I did not test it.

Tool calls (4):
1. `grep` for capture-row wording across `cmd`, `internal`, `contracts` and `docs/overview.md`: the parent had searched only part of the tree for this wording.
2. `grep` for writers of the plan-ahead record's marks: the parent had not listed writers outside the row.
3. `grep` for `lym drift capture|defer` mentions, plus a read of `internal/pairteardown/parkmark.go`: its settle code was not in context.
4. `grep` for consumers of `AheadAlignOutcome`, `RealignProposal` and the realigned mark: the parent had not searched for them after adding `Halt`.
