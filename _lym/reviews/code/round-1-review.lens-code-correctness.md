```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes with one concrete case, failures included.

**Per function or branch, the case I ran, and the result**

- `settlerRefusal`, `arbiterCallerErr` set: it refuses with retry and returns no override. Correct.
- `settlerRefusal`, marker unreadable: it refuses with retry. Correct.
- `settlerRefusal`, arbiter caller with no hold, past deadline or no marker: it refuses with `circlingWayArbiterDone`. Correct.
- `settlerRefusal`, non-arbiter caller with a held marker (attempt 2, deadline in the future): it returns no refusal, the marker and `overrides=true`. Correct.
- `settlerRefusal`, non-arbiter caller with no marker or a marker past its deadline: it returns no override. Correct for the code as written. The arbiter call may still be live in `concludeWait` past the marker's deadline while it extends the deadline. That path is the same as before the diff and is not a finding.
- `circlingVerb`, override, record succeeds, `endArbiterAttempt` succeeds: the event and envelope name the ended attempt. Correct.
- `circlingVerb`, override, record fails (`ErrCirclingDecided` from an arbiter that recorded first): it refuses before ending anything and the attempt is untouched. Correct.
- `circlingVerb`, override, record succeeds, `endArbiterAttempt` fails: it records the settle event and refuses with the decision recorded and the deadline named. This is correct only when no arbiter conclusion runs in between. See F2.
- `preRun` `endArbiterAttempt`, `MarkArbiterOverridden` fails (directory not writable): it returns the error and stops no strand. The arbiter then concludes unmarked, so a budget hand-on can withdraw the parent's decision. The verb's refusal still says "the decision stays recorded". This is part of F2.
- `preRun` `endArbiterAttempt`, marker with an empty `StrandGUID`: it marks and returns nil, relying on the check in `settleFresh`. This is wrong under a race. See F1.
- `preRun` `endArbiterAttempt`, marker with a GUID and `pairShuttleRunner` fails: the mark stands and the error is returned. The arbiter then ends at its own verdict or at the deadline as an overridden hand-on, as the refusal says. Correct.
- `preRun` `endArbiterAttempt`, `StopStrand` succeeds: the driver's `run.Wait` returns non-done, then `concludeWait` calls `stopRunAndHandOn(CauseDied)`, then `run.Stop`. The record is already terminal, so `errLeaveRunRecord` makes it a no-op (`shuttleengine/rundir.go:261`). `handOn` then calls `handOnWith`, which finds the overridden mark and ends with cause `overridden`, no withdrawal, and the marker removed. Correct.
- `settleFresh` post-start check, mark present: it stops the run and hands on as overridden, removing the marker through `finish`. Correct. A mark read error is ignored there, and `Wait` follows. `conclude` and `handOnWith` read the mark again and return the error, so the error is not swallowed. Correct.
- `conclude`, overridden over a resume verdict: it hands on as overridden, skipping the precondition and `withdrawClosedDecision`. Correct.
- `conclude`, stat of the mark fails: it returns the error. The marker stays and no envelope is written. That matches the error handling of the code around it. Correct.
- `handOnWith`, overridden: it builds an envelope with cause `overridden`, keeps the commits, withdraws nothing and removes the marker. Correct.
- `settleExisting`, rerun over an overridden attempt whose strand is gone: `AttachIfLive` finds nothing, and `handOn` hands on as overridden at once. Correct.
- `settleExisting`, rerun over an overridden attempt whose strand is still live: it attaches and waits up to the deadline, with no overridden check before the attach. See F1.
- `MarkArbiterOverridden`, attempt directory missing: `MkdirAll` creates it. Correct.
- `ArbiterOverridden` and `arbiterMarkPresent`, mark absent: returns false with no error. Correct.
- `pairShuttleRunner` extraction: it behaves the same as the old `stepStopRunner` body. Correct.

**Findings**

- **F1. MEDIUM, design.** Location: `internal/loomcli/circling.go:524-538` (`endArbiterAttempt`).
  Summary: the call can skip stopping the arbiter's strand even though the arbiter has started.
  1. `settlerRefusal` reads the marker before the arbiter's `Start` returns, so it has no `StrandGUID`.
  2. The decision is then recorded.
  3. Meanwhile the arbiter call writes the marker with its GUID (`recordStartedArbiter`), finds no mark yet in `settleFresh` (`shedarbiter/call.go:383`), and enters `run.Wait`.
  4. `endArbiterAttempt` writes the mark and returns nil without a stop, because its stale marker has no GUID.

  The arbiter then runs until its verdict or its deadline, while the verb reports `arbiter_attempt_ended`. The same holds after a driver restart: `settleExisting` (`call.go:196-202`) attaches to a live arbiter of an overridden attempt and waits out the deadline, because nothing checks the mark before the attach.

  Fix: after writing the mark, re-read the in-flight marker and stop the GUID it now carries. Also check `ArbiterOverridden` in `settleExisting` before attaching, and stop the live strand there.

- **F2. MEDIUM, design.** Location: `internal/loomcli/circling.go:251-275` (record, then `endArbiterAttempt`).
  Summary: in the window between the parent's `deps.record` and `MarkArbiterOverridden`, the arbiter's call can conclude a hand-on unmarked. `conclude` or `handOnWith` then runs `withdrawClosedDecision` (`shedarbiter/budget.go:102-124`). At a budget escalation the budget rules close, that moves aside the decision the parent just recorded.

  The verb then writes the mark on a finished attempt and reports success with `arbiter_attempt_ended`. The failure path's refusal says "the decision stays recorded". Either way the output contradicts the record.

  An unmarked arbiter `resume` in the same window applies the parent's pending decision under the arbiter's verdict, while the verb says the attempt ended unjudged.

  Fix: after marking, read the attempt's `envelope.json`. If it exists with a cause other than `overridden`, report that the arbiter concluded first, and re-check `PendingCirclingDecision` so the output says whether the decision still stands. Otherwise, mark before recording and remove the mark when the record is refused.

No throwaway repositories were created.

Tool calls:
1. `grep` in `internal/shuttleengine` for the `errLeaveRunRecord` handling in `updateRunState` and for `AttachIfLive`. I needed to know whether a second `run.Stop` after an external `StopStrand` errors, and how an attach to a gone strand behaves; my context did not show either.
