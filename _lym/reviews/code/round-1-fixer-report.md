---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The review asked for all six landing tests in one shared-rig test. Five are subtests over one rig; TestHubDobbyDeps_RunSettingsReadTheBoardOncePerTick keeps a rig of its own, as the fix allowed, because it rewrites the whole board and needs no setting in any layer, which the land-notice subtest's worktree layer breaks in either order. The review's \"re-measure tier1 twice on the final commit\" was met by two gate runs only, since the gate reuses a pass of an unchanged tree and a raw go test is refused."
---

# Fixer-report, round 1

## Changes

- **F1** (`docs/research/speed/test-time-remeasure-2026-12-06/report.md`, `docs/research/README.md`):
  the preamble's `outcome` and the index entry's `Outcome:` line now open with `open;`, name what was done to `internal/beamcli`, and say the other ranked packages are not acted on.
  `status: open` and every other line are unchanged.
  Commit: `research: fix F1 …`.
- **F2** (`internal/beamcli/dobbydeps_integration_test.go`, `internal/beamcli/dobbynoticestamp_integration_test.go`, `_lym/landing/summary.md`):
  - `TestHubDobbyDeps_LandingSeamsOverOneRig` holds the five landing tests as sequential subtests over one `landingHub` rig, ordered so each leaves the rig in a state the next accepts:
    `LandsOnlyAFlaggedBeam`, `MarkReadyCommitsAnUncommittedFlaggedRecord`, `FileTaskReleasesTheTaskAndCodeReviewCapsReadTheHubConfig`, `PullRequestRecordedReadsTheBeamLandingRecord`, `LandNoticeReadsTheRunsWorktreeLayer`.
    The first needs a beam not yet flagged ready, and the last two need no landing record and no worktree-layer setting before them.
  - `TestHubDobbyDeps_RunMailsCarryTheRunsAutonomy` holds the two orch-mail tests as subtests over one `orchMailHub` rig.
    The second subtest reads only the mails posted after the first, with `postedMails(t, prime)[postedBefore:]`; the expected lists are unchanged.
  - Every assertion is kept.
  - The summary's "What changed" and "Measurements" sections now state the shared rigs, the kept-separate test with its reason, and the final tier1 walls.
    The final rows are gate walls of 8.9 s and 23.6 s, with the go test column "not taken", because a raw `go test` is refused here and the gate reuses a pass of an unchanged tree.
    The 10 s target is met in one of the two runs.
  - Commits: `beamcli tests: fix F2 — run the landing and orch-mail tests as subtests over one rig each`, and a follow-up that corrects the parent test's ordering comment.
- **Red-check:**
  - Broke the not-ready refusal in `land` (`internal/beamcli/land.go`, `if !ready` made `if !ready && false`).
    `TestHubDobbyDeps_LandingSeamsOverOneRig/LandsOnlyAFlaggedBeam` failed with `Land() = <nil> for an unflagged beam; want a refusal naming `lym beam ready b``.
  - Broke `runAutonomyStamps.stamp` in `internal/beamcli/dobbydeps.go` (returned the line unstamped).
    Both `TestHubDobbyDeps_RunMailsCarryTheRunsAutonomy` subtests failed on their posted-mail lists.
  - Both breaks were restored by editing back; `git diff` then showed only the two test files.
  - The other four landing subtests moved with their assertions unchanged and were not red-checked individually.
- The `lym gate test ./internal/beamcli --tier 1` run on the final tree passed: 349 passed, 1 skipped, 0 failed.
  The comment-only follow-up commit was checked with `go vet` and `lym loom lint-comments`, not re-run through the gate.

## Self-check

- fix-code-correctness, MEDIUM: the summary's "Six" and "Eight" counts were wrong, since five landing tests merged. Fixed: the bullet no longer pins a count.
- fix-code-correctness, LOW: the parent test's doc comment overstated the ordering constraint. Fixed: it now names the real constraints.
- fix-consistency, LOW: summary bullets named test functions that are now subtests. Fixed: both bullets name the parent or the subtest.
- fix-proposal, MEDIUM: the same count error as the first finding. Fixed with it.
- fix-proposal, LOW: the measurement text compared walls from different methods and gave an unsupported load claim. Fixed: the text says the sets are not strictly comparable and that the target is met in one of two runs.
- fix-proposal, LOW: subtest coupling through rig state. No change: no cascade found, and each later subtest sets its own state.
- fix-affected-set: no findings.

All four forks returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None. F3 is a `decision`-class finding held by the parent and is not reported here.
