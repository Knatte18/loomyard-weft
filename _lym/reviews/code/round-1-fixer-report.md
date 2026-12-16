---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The LymReason assertion sits in the watch_test.go case where one pair pause fails, on p2's request. The case the review named asserts that p1 gets no pause request at all, so it has no reason to read."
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
    disposition: fixed-differently
    reason: "A stall under a wait stops covering only a question, not every stall that is not slowness alone. The proposed condition uncovers a gate stall under a waited verify on the next tick, and a gate chase is due at once, so the wait would cause a chase about the work it was set for."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
---

# Round 1 fixer report

## Changes

- F1: a chased row-overrun stall kept while the run is at work is returned as unread, so it is neither chased nor posted.
- F2: `liftStall` clears every hold, and `lastChase` counts from the latest of the first chase, the last repeat and the lift.
- F3: the wake's pair pauses carry a lym reason, and the `hibernateengine` package doc says so.
- F4: `readPauseStall` lifts the recorded pause stall's hold.
- F5: a pause with no lym reason clears a standing entry's.
- F6: the run notices read a paused batten run's child.
- F7: the `halt_chase_min` template text and the `HaltChaseMin` and `haltChaseMinKey` comments describe the repeats and the later post.
- F8: the three chase stencils name the lym pause stall, the wait verb, the second chase and the unrepeated relay.
- F9, F12: the role file and the verb's help quote the stall key and say when a wait's end posts.
- F10: see the disposition.
- F11: the rows that compare first chases also assert the count of all chase lines.
- F13, F14: a lym pause chase at a batten stop names the batten verbs, and a question's post asks about the question.
- F15: the desktop-launcher section is back; the room came from merging lines in the stall-chase section.
- F16: `lym beam chase-wait` joins each unread worktree's error into its refusal.
- F17: the pause reason is cut at `pauseReasonMax`.
- F18: the study and the research index name `stall-watch-fixes`.
- F19: the idle and pause posts word the length as the stall's own.
- F20: the beam group's help and the verb's help agree that chase-wait runs from anywhere in the hub.

The change description is updated for F2, F3, F5, F6, F10, F11 and F13, and `lym loom validate-description` passes.

### Red checks

Each was broken in the working tree, seen to fail, and restored.

- `TestKnockOffs_RowOverrunStall/AChasedStallIsNotReopenedUnchased/AfterWorkUnderWay` (halts and full): without the unread kind, extra chase lines, and at full a Slack post.
- `TestKnockOffs_StallChase/AHoldAfterTheChaseIsQuiet...` and `TestKnockOffs_ChasePrecedence/AQuestionCoveredByAVerifyChaseStaysCovered...`: failed with `liftStall` clearing only unchased holds.
- `TestKnockOffs_StallChase/AnotherPauseOverALymOne...`: failed without the lift in `readPauseStall`.
- `TestKnockOffs_ChaseWait/AWaitOnAChasedVerifyLeavesAQuestion...`: failed without the wait clause in `coverStall`.
- `TestRunNotice_Conditions/ARunWhoseBattenStateIsPaused...`: no notice without the paused state admitted.
- `TestKnockOffs_IdleStall/UnderFullItIsChasedAgainAndPosted...`: post mismatch with the idle wording removed.
- `TestSequence/a_pair_pause_that_fails...`: failed without `LymReason` on the wake's request.
- `TestPause/a_pause_with_no_lym_reason_over_a_lym_entry...`: the reason stayed without the clear.
- F11 counts, with a repeat sent on every probe tick: rows of `TestKnockOffs_ChasePrecedence`, `TestKnockOffs_IdleStall` and `TestKnockOffs_GateAndVerifyStalls` failed.
  `TestKnockOffs_RowOverrunStall` did not fail under this break, and neither did rows whose last tick is the chase's own; their added counts are not red-checked, bar the F1 rows above.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, `hibernateengine` package doc still called the wake's entry plain: fixed.
- fix-code-consistency, LOW, the change description's Tests section left out the line counts: fixed.
- fix-proposal, MEDIUM, F10's condition uncovers gate and halt stalls under a waited stall: fixed, as the F10 disposition says.

## Disputed

## Deferred

## Rulings
