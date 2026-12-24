---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed ClearFailed at the hold-ended return leaves the outcome failed after a halted and resumed wait, and erases a failed verdict a batch leader wrote during the wait. The wait now writes a failed outcome that the run's next join drops, and ClearFailed does not exist."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

## Changes

- F1: `landingHoldDeps` fails the read of the holds when the board holds no entry.
  The unverified point: tiers 1 and 2 of `internal/loomcli` pass with the check in place.
  `TestLandingDeps_MarkTaskDone` asserts the error on an absent board file.
  Red check: with the check disabled it failed with "Hold.Actions() on an absent board = [], nil".
- F2: `aBatchLandsItsRuns` queues the held run `waiting` and holds the leader's own landing under the lock.
  The unverified points: the gate record holds one line, since the second pass reuses the result for the same tree.
  The landed commit need not be the gated one, so the test compares their trees.
  Red checks, each through `TestFinalizeQueue_RunsLandOverOneHub` at tier 1:
  without the hold read in `batchMember.stands` it failed because `waiting` landed;
  without `stopForHold` in `landPrefix` it failed with "waits of the leader for its hold = 0".
- F3: the loom status spec describes the wait for a held landing and that `pause_after` ends it.
- F5: `Entry.UntilRejoin` and `Store.FailUntilRejoin` in `internal/landingqueue`;
  `waitForHold` uses it through the new `failUndecidedEntry`, which `keepOutOfBatches` shares.
  New row `JoinDropsAFailedOutcomeGivenUntilRejoinAndKeepsALaterVerdict` in `TestStore_Entries`.
  Red check: with `Join` keeping every failed outcome, the row failed on the first join.
  No test drives this through `waitForHold`.
- F6: `batchMember.stands` logs a warning for an unread board.
  The added lines took `finalize_batch.go` past the file length cap,
  so the judging of a batch member moved unchanged to `internal/landingshed/finalize_member.go`.
- F7: both replay refusals name `depends_on` or `holds`; no test asserted the old text.
- F8: the help of `lym loom pause` names the wait for a held landing.

The edits of all findings were made in one round and checked by one gate, then committed one finding at a time.

## Self-check

- fix-code-correctness, MEDIUM, F5 outcome stays failed after a halted and resumed wait: fixed with own change (the failed outcome lasts until the next join).
- fix-code-correctness, LOW, `ClearFailed` erases a batch leader's verdict: fixed with own change (merged with the fix-proposal finding of the same).
- fix-code-consistency, LOW, the spec's elapsed sentence reads as the held landing's only: fixed as proposed.
- fix-proposal, LOW, F5 defect remains on the other exits: fixed with own change (duplicate of the first line).
- fix-proposal, LOW, `ClearFailed` erases a failed verdict: fixed with own change (duplicate of the second line).

## Disputed

## Deferred

## Handed to the parent

## Rulings
