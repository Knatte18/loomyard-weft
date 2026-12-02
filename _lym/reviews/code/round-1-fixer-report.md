---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
---

# Fixer-report, round 1

F2 is `decision`-class and went to the parent; it is neither fixed nor reported here.

## Changes

Commits, by file group:

- `beamcli: fix F1, F9, F10, F11, F14`
  - F1: `land` takes the caller's strand and refuses one that is neither empty nor an orch, before any read.
    `landAdmitsStrand` in `internal/beamcli/land.go` does the check through `agentname` alone: `agentconfig` is not imported.
    `landCmd` reads `agentname.StrandNameEnv`; the dobby's `Land` seam passes `""`, since it asks only once the review is over.
    The `lym beam land` help names the admission, and `pattern/PATTERN-landing.md` names `lym beam land` beside `lym loom pr-continue` in the review-ending rule.
    `TestLand` has a non-orch row refused and an orch row admitted.
  - F9: `markReady`'s way forward says the dobby merges the beam into its parent, through its pull request when one is recorded, and keeps the review clause.
  - F10: the refusals of `prOpen` and `prUpdate` under `openForReview` end with ``then run `lym beam ready <slug>` again``.
  - F11: `recordedPullRequestUpdatable` reads the recorded pull request's status first, and `openForReview` calls `prUpdate` only for an open one.
    `TestMarkReady` has a closed-behind-the-head row that asserts no push and no Edit call.
  - F14: rows for a blocked draft under review, a failing open, a failing update, `reviewWait` with no API, an unreadable file in `ReinterpretPullRequestMergeIn`, and a merge-in set in a board entry's `run_settings` at `LookupPullRequest`.
- `dobbyengine: fix F3, F7`
  - F3: `landBeam` returns early for an awaiting reading when the episode is closed.
    A subtest runs passing, awaiting, passing and asserts one land and no notice.
  - F7: a subtest runs an awaiting step and then a passing step whose land fails, and asserts the review-wait notice and then the refusal.
- `dobbyengine: fix F4`: `RenameRunSettingsValues` deletes `beam.pull_request: merge-in` and returns a line saying so.
  `internal/hubreconcile/carry_test.go` has a row beside a renamed autonomy and a row for the value alone.
  The alone row was added after the self-check and has its own commit.
- `dobbyengine: fix F5`: the template's `pull_request` comment ends at trail.
- `hubgeom: fix F6`: the chain test compares `MergeTask` and has a `<beam>-merge-in` row.
- `hubgeom: fix F12`: `parentOfChain` no longer marks a merge task.
- `landingshed: fix F8`: `ResolvePullRequest`'s doc, `doc.go` and `docs/overview.md`.
- `landingshed: fix F13`: `beamModeUnreadableReason` joins `beamsetting.PullRequestValues()`.

## Gate repair

The gate refused two comments before any test ran: a line of 120 characters in `land` and a wrapped sentence with an over-long line in `RenameRunSettingsValues`.
Both comments now break at sentence boundaries, one sentence per line, and no code changed.

## Red-check

Each break was made in the tree and all of them ran in one `lym gate test --tier 1` call with a `-run` filter; each test below ran and failed, and every break was restored with `git diff` showing only the intended changes.

- `TestLand/NonOrchAgentSessionRefusedBeforeAnyReadNamingTheOperator`: `landAdmitsStrand` returned true for every strand.
- `TestMarkReady/ReviewWithAFailingOpenRefusedNamingTheCauseAndReady` and `.../ReviewWithAFailingUpdateRefusedNamingTheCauseAndReady`: the wrapped refusals lost their `then run ... again` suffix.
- `TestMarkReady/ReviewWithAClosedRecordedOneBehindTheHeadChangesNothingOnGitHub`: the status guard before `prUpdate` was disabled, so the beam was pushed.
- `TestMarkReady/ReviewBlockedDraftRefusedNamingUpdate`: `!merge.Draft` was removed from the blocked-under-review pass.
- `TestReviewWait/ReviewWithNoPullRequestAPIIsAnError`: the nil-API branch returned no error.
- `TestLandBeam`: the F3 subtest failed with the closed-episode condition reverted, and the F7 subtest failed with the refusal guard widened to `record.Land != nil`.
- `TestCarryMovedRunSettings_RenamedBeamValuesAreRewritten/pull_request_merge_in_is_dropped`: the drop was disabled.
- `TestReinterpretPullRequestMergeIn_UnreadableFileIsFlagged`: the could-not-be-read flag was removed.
- `TestTaskSettingChain/MergeTaskOfABeamIsMarkedOnItsHead`: the mark at `tasksetting.go:74` was set false.

Not red-checked:
- The `TestLookupTaskSettings` row for a merge-in in a board entry's `run_settings`: its refusal rests on the shared value check, and no cheap break of that check was found.
- The carry row for the value alone, added after the break run: it passed, and it runs through the same deleted-code path the other carry row failed on.

## Self-check

- fix-code-correctness, MEDIUM, `parentOfChain` loses the mark for a merge task whose board entry is gone (same case as fix-proposal's second finding): disputed, every fix worse.
  Keeping the mark brings back the defect F12 fixed: on a chain `parentOfChain` builds, every place after the head has `Entry` false, so the head cannot be told from a task pair's merge-suffixed head (`internal/hubgeom/tasksetting.go` `parentOfChain`).
  A merge task is filed on the board and its entry stays until it lands.
- fix-code-correctness, LOW, the closed-episode guard also silences a review notice after a parent-owner notice: disputed, every fix worse.
  `recordLand`'s contract closes every episode that is neither a refusal nor a review wait, so a re-post would break it (`internal/dobbyengine/land.go`, the doc of `recordLand`).
- fix-proposal, LOW, an awaiting reading stays inert once the landing was asked for: disputed, every fix worse.
  Reopening the closed episode on an awaiting reading is the defect F3 reports.
- fix-proposal, LOW, an empty `beam: {}` after the drop, with `PrepareRunSettings` acceptance unverified: fixed, with the carry row for the value alone; it passes the `PrepareRunSettings` check of that test.
- fix-affected-set, LOW, run profiles that hold a merge-in are neither renamed nor dropped: deferred, see below.
- fix-affected-set, LOW, "with no review" stands in `prreview.go:38`, `prreview.go:131`, `finalize.go:297`, `finalize_pr.go:35` and `finalize_pr.go:458`: disputed, premise false.
  Each describes what the landing step itself does, and a landing step runs no review; the beam's review wait is the dobby's step before the landing is asked for (`internal/landingshed/finalize_pr.go:35`).
- fix-consistency, LOW, the reed menu's `land` item runs `lym beam land {slug}`, which now refuses a non-orch agent strand: deferred, see below.

All four forks returned a report.

## Disputed

None of the review's findings is disputed; the disputes above are of self-check findings.

## Deferred

- The run profiles' `merge-in` (fix-affected-set): `renameProfileValues` would need a drop for `merge-in`, and whether a hub's profiles can carry that value is unverified.
  Closing it needs the parent's call on whether to carry profiles too.
- The reed menu's `land` item (fix-consistency): what strand reed's menu entries run under is unverified (`internal/reedengine/template_posix.yaml:56-58`).
  If it is a non-orch agent strand, the item is refused and the operator's menu needs another route; the parent or operator checks which strand a menu item carries.

## Rulings

None reached this round.
