```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix-consistency lens, meaning whether each change agrees with its siblings and whether any twin of a changed text was left stale.

**Findings**

1. **MEDIUM — orphan definition left in twins.**
   - Changed text: F6 and F11 widened the orphan definition in `pattern/PATTERN-pair-remote.md` and `internal/dobbyengine/doc.go:176`. The same definition still reads "neither a board entry nor a batten record" in other places:
     - `internal/dobbyengine/orphan.go:1`
     - `internal/dobbyengine/orphan.go:131`, the notice text sent to the operator
     - `internal/dobbyengine/leftover.go:38`, the `LeftoverOrphan` doc
     - `internal/pairteardown/doc.go:207` and `:214`, the `RemoveOrphanPair` doc
   - Summary: the definition now has two versions. The `orphan.go:131` notice is the only one an operator reads. It tells them an open review pair has no owner, and it never mentions the review-pair record.
   - Evidence: the grep output above, which has all five lines. These are the same definition the review's F6 and F11 cite.

2. **LOW — change description order is stale.**
   - Changed text: `_lym/landing/summary.md`, the `internal/prreview` bullet under "What changes".
   - Summary: the bullet says `Review` "then makes that pair over the head branch, records it in a machine-local review-pair record". F15 reversed that order, so `Review` now records first and drops the entry again when the add fails.
   - Evidence: `internal/prreview/review.go` calls `RecordPair` before `Add`. The same round's `doc.go` text already says "before making the pair".

3. **LOW — test header comment omits the new step.**
   - Changed text: the comment above `TestReview_MakesAPairOverTheHeadBranchAndOpensItsAgent`.
   - Summary: it lists the checks and the three refusals. It does not say the test now also reviews a second pull request (#10) and asserts that the record holds both pairs.
   - Evidence: the new tail of `review_test.go`, and the F5 text in `summary.md`'s Tests section, which does mention it.

I found no other disagreement among the changed files. The `cli.go` Long text, the `prreview/doc.go` text and `summary.md`'s design decisions agree with each other on the records-branch claim.

**Tool calls**
- One `grep` for the orphan-definition and "stay local" phrases across `*.md`, `*.go` and `*.yaml`. My context shows only the changed spots, so I needed it to find twins elsewhere.

No throwaway repositories created.
