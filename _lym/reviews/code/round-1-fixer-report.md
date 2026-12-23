---
dispositions:
  - id: F1
    disposition: fixed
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
    reason: "The retry reads the tip of refs/heads/<branch>, not CurrentSHA as proposed. CurrentSHA reads HEAD, so a worktree switched to another branch during a backoff would send that branch's commit to the pushed branch. A refusal on the retry also gets its own outcome class, so it is recorded as secret_file and not as other."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

## What changed

- **F1.** `DiscardFacts.LocalTipWithheld` keeps a local tip with a secret file out of the discard's tag pushes on origin.
  The leftover code tags of an earlier teardown are filtered the same way in `teardownRun.publishableTags`.
  The premise left unverified holds: `snapshotReader.localRefs` maps a tag to its commit.
- **F2.** The refusal names `fabric.secret_paths` through `configengine.KeyName`.
- **F3.** `archiveOwnerTip` tags a withheld code tip locally and pushes nothing.
  The hand-over notice names the tag, and `HandOverOwnedElsewhere` goes on past the refused push.
  The unverified premise holds: the local removal accepts a pair whose code tip only a local tag holds.
- **F4.** A new `pauseRun` seam pauses the run unless it has a pause of its own.
- **F5.** `ParentAheadFacts.Withheld` leaves the parent branch alone.
- **F6.** `pushJob.pushRetriedTip` checks the tip it sends; `SendLimit`'s comment covers the transport retry.
- **F7.** A failed pause posts its notice once per refusal.
- **F8, F9.** `PATTERN-owner-machine.md` and the help of `lym fabric push` state the refusal.
- **F10.** The change description names the file-length test as not run on its own.
  The guard step of the later gate calls ran it, and it passes.

The test-count baseline of `internal/pairteardown` was raised by one for the new hand-over subtest, with its reason.

### Red checks

Each of these failed with the code it covers broken, and passed once restored.

- `TestDiscardFlows`, both withheld-tip rows: the rule ignored `LocalTipWithheld`.
- `TestHandOverFlows/AParentTipHoldingASecretFileIsLeftAlone`: the rule ignored `Withheld`; it listed the parent's tag.
- `TestPushSide/SecretFileRetryStopsAtOnce`: the `OutcomeSecretFile` case was gone; the class came out `other`.
- `TestPrePushCheckGuard` and `TestPusherDeps`, secret-file rows: `pauseOnSecretFile` called `pause`.
- `ARetryChecksTheTipItSends`: the retry's check was skipped; the push succeeded.
- `UnpushedSecretFileALaterCommitDeletesIsRefused`: broken in turn, `readOrigin`'s withheld read,
  the leftover-tag filter and the check in `codeTagPushOf`.
- `ACodeTipWithASecretFileStaysOnThisMachineAndTheHandOverFinishes`: the owner archive pushed the refused tag.
- `TestPusher_SeamsOverAHubWithOnePair`: `pauseRun` treated any live pause as the run's own.

The `SecretFileIsRefusedBeforeThePush` row only changed the key it passes in, so it was not red-checked.

No test covers the parent-tip read in `readParentAhead`, the once-per-refusal guard of F7 or the notice of a withheld tag.

## Self-check

The three lens forks all returned a report.

- fix-code-consistency, MEDIUM, a failed or pending discard names a hand push of the withheld tag: fixed.
- fix-code-correctness, MEDIUM, the same: fixed (merged).
- fix-proposal, MEDIUM, the same: fixed (merged).
- fix-code-consistency, LOW, the `prePushCheckOf` comment is false for the secret-file stop: fixed.
- fix-code-consistency, LOW, the `HandOverTips` comment is stale: fixed.
- fix-code-consistency, LOW, the header of `ownerarchive.go` is stale: fixed.
- fix-code-correctness, LOW, no test catches a defect in the `pauseRun` closure: fixed.
- fix-code-correctness, LOW, a takeover does not report a withheld tag: fixed (merged with the next).
- fix-proposal, LOW, the takeover, orphan and bench flows do not name the withheld tag: fixed with a notice to the orch.
- fix-proposal, LOW, the retry sends HEAD and not the branch's tip: fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
