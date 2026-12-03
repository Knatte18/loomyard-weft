```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix set (F1–F4) for twins left stale. One finding. All other twins I checked agree.

**LOW — `JudgedSpent` is not reset where `Spent` is reset to 0.**
- Changed text: `internal/landingshed/finalize.go` `gateAndFix` and `internal/landingshed/finalize_batch.go` `failAsCulprit`, where `repairedEarlier = rec.Judged != "" && rec.Spent == rec.JudgedSpent`. It depends on `JudgedSpent` in `internal/landingshed/fixerattempts.go`.
- Twin left as it was: `internal/landingshed/finalize.go:1581` sets `rec.FixReview, rec.Spent = review.reportPath, 0` on a fix-review rejection, and leaves `Judged` and `JudgedSpent` alone.
- Case: `Judged` was set at `Spent=2`, so `JudgedSpent=2`. A later review rejection resets `Spent` to 0. The fixer then spends 2 turns on the review's findings, so `Spent == JudgedSpent == 2`. A spent halt then says "an earlier failure, which has since passed", though the turns went to the review findings.
- Reachability: needs a `Judged` left over from an earlier let-through, and the entry then reaching a rejection. This is narrow.
- Why it matters: the reviewer's proposed equality assumes `Spent` only grows after `Judged` is set. That assumption no longer holds once `Spent` can be reset.
- Possible remedy, not applied: set `JudgedSpent` to 0 and `Judged` to "" at line 1581, or compare `Spent >= JudgedSpent` with a reset.

Other twins checked, all consistent:
- **Docs:** the doc comments in `fixerrun.go`, `finalize.go` and `doc.go` and the expected test substring all use "which has since passed". A grep for "since repaired" over `.go` and `.md` files outside `_lym` finds no leftover.
- **Writers of `Judged`:** only `letThrough` and `rebaseAfterParentMerge`, which leaves `JudgedSpent` unchanged as the review asked.
- **Readers of `repairedEarlier`:** only the two sites updated.
- **F1 callers:** the callers of `leakedOutsideAnyTest` are `failedTargets` and `TierRunFailures`. Both are covered by the new rows, and `TierFailureNames` and `PackagesFailedOutsideTests` do not use it.

Further tool calls: 1. A grep over non-test `.go` files for `Spent` writes, to find any reset of `Spent` that could break the `rec.Spent == rec.JudgedSpent` assumption. My context did not show every `Spent` writer.

No throwaway repositories created.
