# shuttleengine: fix the flaky concurrent-send test beside a re-prompt

`TestRun_Send_ConcurrentSendsTypeInSequence/a_send_beside_a_gated_re-prompt` failed once and passed on a second run of the same head.
The cause is a race in the test itself.
It started the notice `Run.Send` beside `Wait` with no ordering,
so the send could arrive while a gate evaluation held the session, where `Send` correctly refuses it with `ErrSessionBusy`.

Only `internal/shuttleengine/run_test.go` changes.
In `gatedRunWithNotice`:

- The notice send starts from `paneReed`'s new `onFirstKey` hook, as the re-prompt types its first key.
  The first gate evaluation has returned by then, and the notice contends with the re-prompt for the run's send lock.
- The writer's second turn end is appended only after that `Send` has returned,
  so the second gate evaluation cannot hold the session against the notice.
- A 30-second wall-clock failsafe fails the test if the notice `Send` never returns.
  A re-prompt that types no key leaves the turn free to end, and the test fails on its assertions instead of hanging.

The subtest also asserts more than before: the re-prompt types first and the notice after it, where either order used to pass.

## Design decisions

- No production code changes.
  The refusal under a gate hold is intended behavior,
  and the in-process concurrent caller in `internal/seatengine` (`noticeSender.deliver`) retries `ErrSessionBusy`.
- There is no failing-first demonstration: with no production fix, the changed test is expected to pass on the base commit too.

## Merge danger

**Door:** two-way
**Blast radius:** shuttleengine
