---
dispositions:
  - id: F24
    disposition: fixed-differently
    reason: "The link refusal covers more than reflogs: it also refuses linked records-side git files and lock files, which the proposal left as bounds, since the added decision asks a refusal for each git file a run still writes. The proposed card 7 row 'a branch with no reflog gets none' is left out, since card 2's gitexec test pins that behaviour. The part asking the parent to record the remaining bounds in D7 is dropped, and the bounds are stated in cards 7, 8 and 12."
  - id: F25
    disposition: fixed
  - id: F26
    disposition: fixed
  - id: F27
    disposition: fixed-differently
    reason: "No exported RemoteOnlyCommitsOf is created: the body is the unexported remoteOnlyCommitsOf, which RemoteOnlyCommits and HostResetOwnBranch both call, so the exported form the proposal kept would have had no caller of its own."
  - id: F28
    disposition: fixed-differently
    reason: "HostMergeFastForwards takes noFastForward as well as sourceDescendsFromTip. The proposed one-argument form returns its argument, and the in-process merge start also honours the action's NoFastForward."
  - id: F29
    disposition: fixed
---

# Round 3 fixer report

## Changes

- **F24.**
  Card 2 adds `gitexec.StopReflogs` and `TestStopReflogs_LaterGitWritesNoReflog`, and card 13 calls the switch in both new host kinds.
  Card 6 adds `HostLinkedGitFileRefusal` with its rows.
  Card 7 adds `refuseLinkedGitFiles`, runs it in `moveOwnRef` and before `ResetMoving` takes a lock, drops the sentence that the reflog entry lands in the common dir, and replaces the reflog-mark assertion with the symlinked-reflog row.
  Card 8 adds `refuseLinkedRecordsGitFiles` before the records lock, the check before the host fetch and a symlinked records reflog row.
  Card 12 checks before the reset's fetch and the records push, and its records-side bound is rewritten.
- **F25.**
  Card 3 adds `UpdateRemoteBranchLeasedUnderHeldLocks`, pins the card's runner-calling methods in the boundary test and updates the comments the new push makes false.
  Card 7 calls it from `pushOwnBranchLeased`, adds its banned token and a `ResetMoving` row with `Push` set.
- **F26.**
  Card 3 presets the geometry of a `NewAtGitDir` handle and asserts it.
  Card 8 gains the row that merges a parent commit only origin holds.
- **F27.**
  Card 12 runs the whole origin read on the `HostGit` common-dir handle and passes the `HostGit` to `HostResetOwnBranch`.
- **F28.**
  Card 6 adds `HostMergeFastForwards` and `HostMergeMessage` with rows, and card 8's runners act on their answers.
- **F29.**
  The no-follow lock subtest moves from card 7's `TestHostGit` to `internal/lock`'s `TestTryAcquireWriteLock`.
  That the moved assertion fails once its code is broken is unverified, since the code does not exist yet.
- **Red checks.** The round changes plan cards only, so no test was run.
- **Plan validation.** `lym loom validate-plan` answers `ok: true`, with one informational finding on card 5's new unit.

## Self-check

- fix-consistency 1, LOW (no rows for `HostLinkedGitFileRefusal`): fixed.
- fix-consistency 2, LOW (overview and card 8 list the older records-side exceptions only): fixed.
- fix-consistency 3, LOW (comments the leased push makes false): fixed.
- fix-claims 1, MEDIUM (the records push's lock files were not checked): fixed, card 8 walks the records lock directory and drops the push lock the pair push does not take.
- fix-claims 2, MEDIUM (wrong failed-push example in card 12's bound): fixed, the clause is removed.
- fix-claims 3, LOW (the no-origin answer of `remoteOnlyCommitsOf`): fixed.
- fix-proposal 1, MEDIUM (host reset fails with no origin): fixed, merged with fix-claims 3.
- fix-affected-set 1, LOW (stale comments): fixed, merged with fix-consistency 3.
- fix-affected-set 2, LOW (the `webster` and loom kinds still append reflogs): deferred, below.
- fix-affected-set 3, LOW (card 7's row repeats a `gitexec` test): fixed, the row and its `Uses` entry are removed.

## Disputed

None.

## Deferred

- **D7's text (part of F24).**
  The parent records in D7, as its added entry requires, the bounds cards 7, 8 and 12 now state:
  the tent can plant a link between the lstat and git's own open, and a reflog that exists as a regular file still takes an entry, since `core.logAllRefUpdates=false` only stops creating one.
  The record lies outside this round's write surface.
- **Reach of the added decision (fix-affected-set 2).**
  It says every host git run for a tented session writes no reflog.
  The cards apply it to the `fabric-merge` and `webster-reset` kinds, as the review asked;
  the existing `webster` kind and the loom kinds of `lym loom broker-run` also run host git for a tented session and are unchanged.
  The parent decides whether the decision reaches them.

## Rulings

None.
