---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The bounded wait is applied as proposed; the proposed failure message and the comment beside it state one cause as certain, while the timer fires for any notice Send that does not return, so both now name that condition and give the run-clock sleep as a possible cause."
---

# Round 1 fixer report

## Changes

- **F1** (`internal/shuttleengine/run_test.go#gatedRunWithNotice`): `afterNotice` waits for `noticeSent` with a 30 s failsafe timer, which calls `t.Errorf` and lets the step end the turn.
  Commit `9b416d240`.
- **Self-check follow-up**, commit `c8cb4352c`: reworded the failure message and the failsafe comment, as in the F1 reason.
  This is the proposed change not made: the message "a send slept on the run clock while the step held it".
- **Comment layout**, commit `dd672a9b8`: the gate reported a wrapped break in the failsafe comment, so it is now one sentence per line.
- **Premise read:** the first `Sleep` waiting on `noticeSent` with no bound matched the code.

### Red checks

Both ran on `TestRun_Send_ConcurrentSendsTypeInSequence/a_send_beside_a_gated_re-prompt`, and each break was restored, with `git status` clean before the next commit.

- **Failsafe:** added `sc.clock.Sleep(sendVerifyInterval)` after the typing step of the verify loop in `run.go`.
  The test failed after 30.00 s with the timeout message instead of hanging.
- **Send lock**, the fact the review left unverified: removed the `sendMu` lock and unlock from `sendWithin` in `send.go`.
  Over 20 runs the subtest failed in some and passed in the rest, failing on the whole-lines assertion with two `SendKey:Escape` calls in a row.
  The test still detects the broken lock, but only by scheduling, as the review's handler checks describe.

### Gate

`lym gate test ./internal/shuttleengine -- -run TestRun_Send_ConcurrentSendsTypeInSequence -count=100 -v`, run on the final text: 300 passed, 0 failed (tier0).
The red checks ran before the message was reworded and the comment rewrapped, neither of which changes what the test asserts.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: LOW, the timeout message and comment assert a single cause; fixed with own change (wording: "did not return within 30s; a send may have slept on the run clock while the step held it").
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
