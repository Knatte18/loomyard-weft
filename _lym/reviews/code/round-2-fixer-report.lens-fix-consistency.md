```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1 change set (local review-pair removal, `lym pr remove`, reworded claims) for twins left stale.

**MEDIUM — the dobby's orphan notice still tells the operator to run the removal F1 retires.**
- Changed text it concerns: the claim that removing a review pair pushes its records branch. F1 moved that claim to `lym pr remove`, and `internal/prreview/review.go`, the review Long and `internal/prreview/doc.go` now say so.
- Summary: `internal/dobbyengine/orphan.go:131-133` was not updated.
- Evidence: the notice reads "its branches kept under archive tags ... run `lym fabric remove %s` to remove it now". A review pair whose pull request has closed reaches this notice as an orphan. The dobby now removes that pair with `RemoveReviewPair`, with no archive tags and only a local set-aside tag. The notice also sends the operator to `lym fabric remove`, which the F1 text says pushes the records branch under the author's name.
- Fix direction: a review-pair-aware way forward in the notice, or at least stop naming `fabric remove` for a recorded slug.

**LOW — `internal/pairteardown/doc.go` leftover-pairs section.**
- Evidence: the "Leftover pairs" section still opens "It then archives the code and records tips under owner archive tags", followed by the new review-pair sentence.
- Summary: "Neither settles a board claim ... a failed archive removes nothing" now sits after `RemoveReviewPair` and reads as covering it.

No other stale twins. A grep for `fabric remove pr-` and "pushes it to origin" found nothing else outside `_lym`.

Calls made (2, read-only):
1. Grep for stale `fabric remove` and push claims across non-test Go and markdown files. My context lacked a repo-wide sweep.
2. Read `internal/dobbyengine/orphan.go` lines 125-140. My context lacked that file.

No throwaway repositories created.
