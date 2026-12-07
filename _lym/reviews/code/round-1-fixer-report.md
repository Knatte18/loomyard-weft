---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "pusherDeps keeps its check parameter, which its other tests inject; the verb now calls pusherVerbDeps, which picks the check, and a row in TestNewPrePushCheckSkip observes its Guard on a paused pair with origin unreachable"
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "the check stop is cleared in attemptPush once the pause read and the guard pass, not in recordAttempt, since a refused parent step returns before recordAttempt and would keep a stop the check had just passed"
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "workRemains gives the reason only when the worktree is ahead or gone; returning it for a level worktree would report an unpushed push where none exists"
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

## What changed

- F1: `loomcli/pusher.go` gains `pusherVerbDeps`; new row `TheVerbsGuardRunsOnAPausedPair`.
- F2: the row `ALevelPassKeepsAHeldEntryAsNotOwed` seeds `Declined`, `CheckStop` and `LastFailure` and requires them cleared.
- F3, F4: `_lym/landing/summary.md` reads door `one-way`, blast radius `hub`, and describes `LastFailure` as it now is; `lym loom validate-description` passes.
- F5: `recordDeclined` tests its conditions again under the ledger lock. No test drives the race.
- F6: `markOwed` keeps a check stop; `clearCheckStop` runs after the guard. New row `AHoldingPauseKeepsAnEarlierCheckStop`.
- F7: a failure that ends the pusher goes into `LastFailure`; `stoppedPrefix` is gone.
  The unverified fact holds as far as read: `pushUntilLevel` gives a reason for every stop that holds, and the rest are retried by the next start, which records a refused push or a hand-over mark itself.
- F8: the `pause` seam reports whether it paused; new row `AlreadyPaused`.
- F9: `Run` names both formerly silent exits.
- F10: the resume help and `tenderengine/doc.go` name a Bolt hold beside the hub pause and the check stop.
- F11: the amend pattern takes `-c` with its value word; new deny row, settings golden regenerated.
- F12, F13: skip comments corrected; a stop is a `pushStop` whose message is the reason alone.

Red checks, each with the covered code broken and then restored:

- `TestRun`: `ALevelPassKeepsAHeldEntryAsNotOwed`, `AHoldingPauseKeepsAnEarlierCheckStop`, `ACommitWhileExitingWithTheLockTakenByAnother`, `AReadFailureEndingThePusherIsRecordedAsItsLastFailure` and `AConditionFailingOnALevelWorktreeDeclinesNothing` failed.
  The post-level-pass reason row failed under its first name, `AConditionFailingAfterALevelPassIsReturned`; its later form, with a commit ahead, was not broken again.
- `TestPrePushCheckGuard/AlreadyPaused`, `TestNewPrePushCheckSkip/TheVerbsGuardRunsOnAPausedPair`, `TestRows_PatternsDenyAndAllow/amend_commit_amend_after_dash_c_config` and `TestPushSummary/EachOwedBranchSaysWhyItIsNotPushed` failed.
- The rows whose expected `Declined` became empty beside `LastFailure` "push refused" were not broken separately.

## Self-check

- fix-consistency, LOW, `loomcli/doc.go` pause skip: fixed.
- fix-consistency and fix-affected-set, LOW, `runpusher/doc.go` ledger sentence: fixed.
- fix-consistency and fix-affected-set, LOW, `spawnOwed` comment: fixed.
- fix-consistency, fix-code-correctness and fix-affected-set, LOW, a failed read shown as a failed push: fixed; the summary says "retried after its last failure".
- fix-code-correctness and fix-proposal, LOW, a level worktree reported as unpushed: fixed.
- fix-code-correctness, LOW, an old reason shadowing a newer failure: fixed; `recordFailure` drops it, bar a check stop.
- fix-affected-set, LOW, `skipsCheck` lead sentence: fixed.

## Disputed

## Deferred

## Rulings
