---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/circling.go#circlingVerb
    summary: Between the parent's record and the overridden mark, an arbiter call that concludes unmarked runs withdrawClosedDecision and can move aside the parent's fresh decision at a budget-closed escalation, while the verb still reports arbiter_attempt_ended or says the decision stays recorded.
    fix: "In internal/loomcli/circling.go, have the endArbiterAttempt seam report whether the attempt had already concluded: after MarkArbiterOverridden, read the attempt's envelope with loomengine.ReadArbiterEnvelope(loomengine.ArbiterEnvelopePath(dir)); when it is found and its Cause is not sheddriver.CauseOverridden, the arbiter concluded first. In circlingVerb, on that answer, re-read the pending decision (shedadapters.PendingCirclingDecision on the segment's run dir under loomengine.LoomReviewsDir(target)) and output that the arbiter's attempt concluded before the override and whether the recorded decision still stands, with `lym loom circling` as the way forward when it was withdrawn; never emit arbiter_attempt_ended for such an attempt. Apply the same check on the failure path so its refusal does not claim the decision stays recorded when it was withdrawn. Add a TestCirclingVerb_Records or _Refusals row whose fake reports the attempt concluded first. Unverified: whether loomcli already imports sheddriver; if not, compare against the literal cause through loomengine's envelope instead."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/circling.go#preRun
    summary: endArbiterAttempt skips the strand stop when the marker it read had no StrandGUID, but the arbiter call can record its strand and pass its own overridden check before the mark lands, so the arbiter runs to its verdict or deadline while the verb reports the attempt ended; settleExisting likewise attaches to a live strand of an overridden attempt and waits out the deadline.
    fix: "In the endArbiterAttempt closure in preRun, after MarkArbiterOverridden re-read the in-flight marker with loomengine.ReadArbiterMarker(markerPath) and, when it names the same attempt and now carries a StrandGUID, stop that strand through pairShuttleRunner(target).StopStrand; return nil without a stop only when the re-read marker still has no strand. In internal/shedarbiter/call.go settleExisting, read loomengine.ArbiterOverridden(attempt.Dir) before the deadline switch and, when set and a strand guid is known, return c.stopAndHandOn(attempt, guid, sheddriver.CauseOverridden, overriddenReason) instead of attaching. Add a TestCall_Rerun row for a live strand of an overridden attempt that expects no attach, the strand stopped and cause overridden."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-affected-set
    location: contracts/orchrole/role-run-calls.md:56
    summary: The orch's role text still says the circling verbs refuse it while an arbiter holds the stop and tells it to wait for the hand-on or the deadline (role-run-calls.md:56-57, role-chases.md:11), so the parent the board entry asks to override never does.
    fix: "Reword contracts/orchrole/role-run-calls.md lines 56-57 to say that a settled answer is recorded with the brief's circling verb even while the run's arbiter holds the stop; the call ends the arbiter's attempt, and the run resumes with `lym loom resume` once the hand-on with cause `overridden` arrives. Reword contracts/orchrole/role-chases.md line 11 the same way, dropping the claim that the circling verbs refuse at a held stop."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/role-run-calls.md:102
    summary: The orch's role text treats every arbiter hand-on that carries a cause as a fault to investigate, so the hand-on with the new cause overridden that follows each override reads as a fault.
    fix: "In contracts/orchrole/role-run-calls.md, at the paragraph opening \"A review escalation without the arbiter agent's own hand-on is a fault.\", add that a hand-on with cause `overridden` follows the orch's own circling call over a live hold, is no fault, and is settled by `lym loom resume` on the recorded decision; leave `overridden` out of the fault cause list."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/shedarbiter/call_test.go#TestCall_VerdictOutcomes
    summary: No test pins that an overridden attempt's hand-on withdraws no recorded circling decision; the new TestCall_Rerun rows set no budget escalation or pending decision, so a broken guard in handOnWith would move aside the parent's decision with every test green.
    fix: "Add one row to TestCall_VerdictOutcomes in internal/shedarbiter/call_test.go: set up a budget-closed escalation with a pending decision as the existing wantWithdrawn rows do (f.escalateOverBudget with deferredBlockingRound(shedadapters.CirclingAccept)), write loomengine.MarkArbiterOverridden on the attempt directory during the start, end the wait with Outcome shuttleengine.OutcomeTimeout, and expect wantCause sheddriver.CauseOverridden and wantWithdrawn false. Unverified that the row fails once the overridden branch in handOnWith is removed; check it by removing the branch locally before committing."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shedarbiter/doc.go:19
    summary: The package doc still says the verbs admit one settler per stop (line 19) and that a call ends as a hand-on naming a cause in three cases (line 26), which the overridden attempt now contradicts.
    fix: "In internal/shedarbiter/doc.go, reword line 19 to say the marker is the hold the settling verbs read to tell the arbiter's own call from the parent's override, and change line 26 to drop the count or add the overridden attempt as a fourth case."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: internal/loomcli/circling.go#settlerRefusal
    summary: The new comments and help say any non-arbiter caller is the run's parent and that once the hold ends only the parent's call passes, but the code checks no parent identity and admits any caller that is not the run's arbiter strand.
    fix: "Reword the settlerRefusal doc, the circling.go file header lines 12-15, the circlingVerb doc and internal/loomcli/doc.go lines 160-164 to say the verbs take any caller other than the run's arbiter as the run's parent, instead of stating that only the parent passes."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger blast radius `loom` names less than the diff can break: the changed arbiter call in internal/shedarbiter also drives batten's arbiter (internal/battencli/drive.go builds shedarbiter.Deps), whose conclusions now stat the overridden mark and fail on its read error."
    fix: "In _lym/landing/summary.md, change the line to `**Blast radius:** arbiter`."
---

The diff makes the change the board entry's first remedy asks for: the parent's `circling accept` or `continue` passes over a live arbiter hold, records its decision, marks the attempt overridden and stops the arbiter's strand, and the arbiter call ends an overridden attempt as a hand-on that withdraws nothing.
Paths agree: the circling verb's `shedrun.ArbiterAttemptDir(target, shedrun.SelfRunID, n)` is the directory the loom arbiter call's `AttemptDir` uses for the worktree's own run.
After an external `StopStrand`, the arbiter's `run.Wait` ends not done, `concludeWait` stops the already terminal run without error, and `handOnWith` reads the mark, so the stop is handed on at once.
The kept findings are the ordering windows around that path, the orch text that still tells the parent to wait, and stale prose.

### [MEDIUM] The arbiter's conclusion can withdraw the parent's fresh decision

**Location:** `internal/loomcli/circling.go#circlingVerb`
**Issue:** The verb records first and marks after (circling.go:251-275).
An arbiter conclusion between the two is unmarked, so `conclude` or `handOnWith` runs `withdrawClosedDecision` (`internal/shedarbiter/budget.go:102-124`), which moves aside a pending decision at a budget escalation the budget rules close.
The verb then marks a finished attempt and reports `arbiter_attempt_ended`, or on a failed end says the decision stays recorded; either way its output contradicts the record.

### [MEDIUM] A strandless marker read lets the arbiter run on after the override

**Location:** `internal/loomcli/circling.go#preRun`
**Issue:** `endArbiterAttempt` decides whether to stop a strand from the marker `settlerRefusal` read before the record.
If the arbiter call records its strand and passes its own overridden check (`internal/shedarbiter/call.go:383`) before the mark lands, nothing stops the arbiter, and the run waits for its verdict or deadline, the delay the board entry asks to remove.
A restarted driver's `settleExisting` (call.go:196-202) also attaches to a live strand of an overridden attempt without reading the mark.

### [MEDIUM] The orch is still told the circling verbs refuse it under a hold

**Location:** `contracts/orchrole/role-run-calls.md:56`
**Issue:** `role-run-calls.md:56-57` reads "While the run's arbiter still holds a stop, the circling verbs refuse you … settle the stop once its hand-on reaches you or that deadline has passed", and `role-chases.md:11` says the same.
The orch is the run's parent, so following its own text it never makes the override the board entry asks for.

### [MEDIUM] The orch reads the overridden hand-on as a fault

**Location:** `contracts/orchrole/role-run-calls.md:102`
**Issue:** The text classes every review escalation without the arbiter agent's own hand-on as a fault to investigate, and lists hand-on causes.
The hand-on with cause `overridden` that follows each override fits that rule, and nothing tells the orch it is the end of its own override.

### [MEDIUM] No test pins that an overridden hand-on withdraws no decision

**Location:** `internal/shedarbiter/call_test.go#TestCall_VerdictOutcomes`
**Issue:** The guard in `handOnWith` keeps a died or timeout hand-on of an overridden attempt from withdrawing the parent's decision.
`TestCall_VerdictOutcomes` covers withdrawal at a budget-closed escalation but has no overridden row, and the new `TestCall_Rerun` rows set no pending decision, so a broken guard leaves every test green while the parent's record is moved aside.

### [LOW] The arbiter package doc keeps the one-settler rule

**Location:** `internal/shedarbiter/doc.go:19`
**Issue:** Line 19 says the marker serves "a verb that admits one settler per stop", and line 26 counts three hand-on cases; the overridden attempt makes both wrong.

### [LOW] The prose claims a parent identity check the code lacks

**Location:** `internal/loomcli/circling.go#settlerRefusal`
**Issue:** The new text says "Any other caller is the run's parent" and "Once the arbiter's hold ends, only the parent's call passes", but `settlerRefusal` tells callers apart only by whether the strand is the run's arbiter; any other caller is admitted.

### [LOW] The blast radius leaves out batten's arbiter

**Location:** `_lym/landing/summary.md`
**Issue:** `internal/battencli/drive.go` wires `shedarbiter.Deps` too, so the new mark reads in `conclude` and `handOnWith` run in every batten arbiter conclusion, and a stat error there now fails the call.
`loom` does not cover that.

## Rejected

- Missing `Root-Cause:` trailer on 1ff09bcd3: the board entry (issue #412) proposes new behaviour for an idle wait the design caused, not a defect in code, so it does not ask to fix a bug in the rubric's sense.
- The `two-way` door: the mark and the `overridden` cause are read only by the same binary's arbiter call and driver; a revert ignores a leftover mark and prints an unknown cause, so the revert undoes the effect.
- Consumers of the new cause: the driver's `arbitrate` hands back on any non-resume, `drivehandback.go` only prints the cause, and `tacklerconsume.go` is tackler-only, so no switch sends `overridden` into a failure or retry branch.
- The `TestCall_Rerun` row with `wantAttachAfter` of 20 minutes: `AttachIfLive` returns at once when the strand is gone, so the row does not wait out the deadline; the live-strand case is F2.
- `pairShuttleRunner(target)` from the prime: it builds the runner from the task worktree's reed geometry and config, the same geometry `settlerRefusal`'s arbiter check reads.
