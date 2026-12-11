---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- **F1**, commit `62f420817`: `closeRecordedPullRequest` reads the pull request's status first, and halts in a tent only before closing an open one.
  The unverified fact in the `fix` key: `internal/landingshed/prreview_test.go` has no named answer for a merged status with no head, so the new row scripts it inline.
  - Added the `TestPRReview_Call` row `ATentedNoWithAMergedPullRequestRemovesTheRecordWithNoHalt`.
  - Added `wantCalls: ["Status 7"]` to `ATentedNoHaltsBeforeClosingTheRecordedPullRequestAndKeepsTheRecord`, with a `Loosened-Check` trailer.
  - Red check: both rows failed against the old order (the new one got `stuck` with a halt, the existing one saw no `Status 7` call).
- **From the self-check, under F1**, commit `6f4e66497`: `pullRequestRecordCommitter` commits and does not push inside a tent.
  `docs/tenter-network.md` says so.
  - Extended `TestReadsFamily_OverAPairHub/LandingDepsSeams/CommitRecordCommitsTheRunsRecordAndPushesEachCommit`.
  - Red check: with the tent guard disabled it failed, since origin's records branch moved inside the tent.

Gates run: tier0 over `internal/loomcli` and `internal/landingshed`, and tier1 over the `LandingDepsSeams` step, all passed on the committed code.

## Self-check

- fix-code-consistency: no findings. Its unverified note on the record push is the next line's finding.
- fix-code-correctness, MEDIUM, the record push inside a tent: fixed (`6f4e66497`).
- fix-proposal, LOW, the same record push: duplicate of the above, fixed.
- fix-proposal, LOW, a failed status read replaces the tented halt for an open pull request: disputed, `every fix worse`.
  With no successful read the row cannot know a write is due, so halting as tented would block a merged pull request again and would end the re-step of a transient failure.
  A missing tent route already names its own way forward (`internal/githubclient/transport.go:31`),
  and the row's earlier parent-rule read treats a failed tented read the same way (`internal/landingshed/pullrequestmode.go:167`).

## Disputed

None among the review's findings.

## Deferred

None.

## Rulings

None.
