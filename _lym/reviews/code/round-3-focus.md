---
round: 3
focus:
  - "Where a review pair's records branch lives and what removing the pair pushes: internal/prreview/review.go Review calls fabricengine.Topology.Add with OriginBranch set to the head branch; check which records branch name the add adopts or creates, and whether every removal path of that pair (pairteardown.RemoveOrphanPair, the `lym pr remove` verb and `lym fabric remove`) can push that branch to origin under the author's name. Settle whether the task's records-stay-local requirement holds, and whether each doc comment, Long text and refusal message about the removal matches what the code does."
  - "Where tests answer for GitHub's pull-request reads: internal/prreview/head_test.go, internal/prreview/review_test.go and internal/battencli/leftoverpairs_integration_test.go. Check each against PATTERN-test-stand-ins: is any stand-in placed above the module that reaches GitHub, is there more than one per boundary, and do its answers come from recordings that name their source."
---

Both entries restate the open design questions for a fresh read of the diff.
