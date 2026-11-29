---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "handBackRefusedAttempt sets the fallback stop's key from d.judgedKey before reading the status, so with the status unreadable or absent ensureTracked finds the stop tracked under the identity the record holds open, and the hand-back's settle record at the judged key carries that identity and class. Leaving out the d.judged condition holds: an attempt reaches the step only from arbitrate, which runs after settleStop sets judged and judgedKey. The row \"a refused attempt with the status unreadable\" reaches the err branch and asserts the key, identity, class, facts and stamp."
  - id: F2
    status: resolved
    answer: "The row \"a step that fails to run\" in TestGoDriver_FailedArbiterAttemptKeepsTheEscalation, through the new stepErrs field, asserts the judged identity, class review-escalation, history index 1, the recorded facts and the stamp."
  - id: F3
    status: resolved
    answer: The openFoundStop doc says it opens none before the first step and the stop takes a new identity when tracked or handed back. The new row checks through onStartCheck that the corrupt record still stands at the start check, which an identity opened before the first step would have overwritten. That assertion can fail, unlike the proposed one, so the alternative holds.
  - id: F4
    status: resolved
    answer: "The row \"the newest settle record that names a stop gives the identity\" seeds earlier-0, earlier-1 and an identity-less re-step, and expects halt Build/earlier-1 with halts_at_row 2."
  - id: F5
    status: resolved
    answer: "The doc comment now reads \"While the status still shows the stop the arbiter judged, the hand-back keeps that stop's identity and class.\""
  - id: F6
    status: resolved
    answer: The fixer's rebuttal holds. A step error and an undecodable envelope return through handBackFailure before the second closeStop, so the stop stays open. The text in run and doc.go now says the stop is kept until the envelope is read and closes unless the envelope refuses the attempt, which matches every outcome, busy included.
  - id: F7
    status: resolved
  - id: F8
    status: resolved
    answer: The fixer's rebuttal holds, since openFoundStop returns early for a running, done or cancelled run and when the settle records are unreadable. The message "reading it as empty" matches what loadStops does.
---

The fixes of round 1 land as their dispositions state, and `lym gate test ./internal/sheddriver` passes (378 passed, 0 failed).
No changed hunk carries a BLOCKING defect, so this incremental round raises no new finding.

## Rejected

- Focus 1, `handBackRefusedAttempt` with the status unreadable or absent: the hand-back carries the judged stop's key, the identity the record holds open and its class.
  `ensureTracked` returns at once, since `closeStop` never ran and `trackedKey` is the judged key.
  `stamped` and `recordHalt` record the facts, the stamp and the halt entry's row.
  The hand-back's settle record at the judged key closes the attempt for `attemptClosed` once the clock moves past the spawn.
  The test clock is fixed, so no test asserts the closure itself, but the row asserts the settle record's key, which is what closes it.
  The err branch is reached by a test; the absent-status branch takes the same values with no log line and is not a separate defect.
- Focus 2, the order of `closeStop` and the step: a taken attempt closes the stop before the next stop is tracked.
  A busy step closes it too, and it exits without a hand-back.
  A refusal keeps the judged identity and class, as does a step error or an undecodable envelope, which hand back through `handBackFailure` at the status's stop.
  The comments in `run` and `doc.go` and the tests agree with this.
- Focus 3, the unreadable stop record: `openFoundStop` takes the newest settle record's identity, class and halt entry at the key.
  It opens a new identity with an `opened` record when none names the stop, and opens none when the settle records are unreadable too.
  The `openFoundStop` and `settledStopAt` docs, the `doc.go` paragraph, the Warn messages and the `TestGoDriver_BrokenHaltStores` rows match this.
  The `Deps.StopRecord` doc leaves out the case where both stores are unreadable.
  That omission is below the BLOCKING bar an incremental round's new finding needs, so it is not raised.
