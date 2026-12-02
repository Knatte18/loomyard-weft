---
round: 1
focus:
  - "internal/fabricengine/add.go and internal/fabriccore/add.go: does AddOptions.OriginBranch make a local branch tracking origin at its tip, with nothing forked or pushed, for every path (existing pair, missing branch, branch already checked out)?"
  - "internal/prreview/review.go and head.go: does the verb refuse closed, merged and fork pull requests, and does every failure path after the pair exists leave no half-made pair or record?"
  - "internal/prreview/record.go, internal/battencli/leftoverpairs.go and internal/fabriccore/remoteleftover.go: does dobby skip a review pair whose pull request is open, tear it down once closed or merged, and keep it when the GitHub read fails?"
  - "Records: is the review pair's records branch local or named so it cannot collide with the author's branch, and is nothing pushed to the author's branch?"
  - "internal/prreview/agent.go: does the agent open through lym shuttle open with the pull request number and the hub's review skills, as the Wish asks?"
  - "Wish coverage: which Wish bullets (removal on operator request, fork handling, no push to author's branch) have no matching change in the diff?"
  - "Repository rules: pattern/PATTERN-cli-cobra.md, docs/overview.md and cmd/lym/main.go registration follow the repository's constraints, and no new doc names the tooling."
  - "Test economy: internal/prreview/*_test.go, broadflows_test.go and remoteleftover_test.go for duplicated coverage, tautological expectations, or loosened existing assertions."
---

Seed focus from the board entry (issue #325) and the diff stat; no prior round exists.
