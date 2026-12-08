```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged each proposal the fixer carried out (F1–F8). I built concrete cases where a proposed change is wrong or leaves a gap.

**MEDIUM** — `internal/loomcli/circling.go`, `endArbiterAttemptAt` and the override block in `circlingVerb` (F1)
- **Summary:** Using the saved envelope as the only "concluded first" signal leaves a window where the verb still reports `arbiter_attempt_ended` after the arbiter's conclusion has withdrawn the parent's decision.
- **Case:** The arbiter call is inside `handOnWith`, or in the non-resume branch of `conclude`. It has already passed its overridden check and run `withdrawClosedDecision`, which moves aside the budget-closed decision the parent just recorded, but `finish` has not yet written `envelope.json`.
  1. The verb's `MarkArbiterOverridden`, marker re-read, `StopStrand` and `ReadArbiterEnvelope` all run in that gap.
  2. The envelope read gives `settled=false`, so `concludedFirst=false`.
  3. `decisionPending` is never read, and the verb emits `arbiter_attempt_ended` and exits 0.
- **Evidence:**
  - `call.go`: `handOnWith` checks the mark, then `withdrawClosedDecision`, then `finish` writes the envelope.
  - `budget.go:102-124` withdraws before any envelope exists.
  - `circling.go`: the re-read sits under `if endErr != nil || concludedFirst`.
- **Fix:** Re-reading `decisionPending` after every override, not only on `concludedFirst` or `endErr`, closes the false "ended" report for this case.

**LOW** — `circling.go`, the `case !stands` branch (F1)
- **Summary:** "the arbiter's conclusion withdrew it" can be false. `PendingCirclingDecision` also reports false for a decision that has been applied (settled).
- **Case:** The attempt concluded first with a resume verdict over the parent's pending decision, and the driver's relaunch settled that decision before the verb's read. The verb then says the decision was withdrawn and tells the parent to record it again. The run has already moved on, so that re-record is refused as not awaiting.
- **Evidence:** `shedadapters/circling.go`, `PendingCirclingDecision`: `return exists && !settled, nil`.

**LOW** — `contracts/orchrole/role-run-calls.md` (reworded lines 56-57) and `role-chases.md` line 11 (F3)
- **Summary:** The text tells the orch to resume once "the hand-on with cause `overridden` arrives", but some override paths never produce that hand-on.
- **Case 1:** The attempt concluded first and the decision stands. The verb succeeds with `arbiter_concluded_first`, but the hand-on that arrives is the arbiter's own, or one with cause timeout, died or precondition.
- **Case 2:** Ending the attempt fails and the decision stands. The hand-on arrives at the deadline with cause `timeout`.
- **Result:** An orch following the text literally waits for an `overridden` hand-on that never comes, or treats the hand-on that does arrive as a fault under the cause list near line 105.
- **Evidence:** `circling.go`: the `arbiter_concluded_first` result and `circlingWayArbiterUnended` ("ends at its deadline … or at its own hand-on").

No case found against F2 (marker re-read and stopping in `settleExisting`), F4, F5, F6, F7 or F8. `arbiter` is a valid one-word radius: `summaryparser/description.go:61` requires one word, and the validator passed.

No throwaway repositories created.

Tool calls:
1. Grepped `internal/summaryparser` for the blast-radius rule, to test F8's proposed value. My context did not hold the validator's vocabulary.
