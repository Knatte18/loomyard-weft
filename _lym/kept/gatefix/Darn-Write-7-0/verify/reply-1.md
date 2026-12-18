## Fixed

`internal/shedverbs.TestLoopIntegration_ChildTreeDiesWithLoop/a_lym_end_stops_the_run_as_deliberate,_naming_the_ending_process`, fixed in commit `7e3756835`.

- Cause: a race in the step loop, older than this branch (it changes only test imports in `internal/shedverbs`).
  The loop could see its step child die from a lym end before its own SIGTERM was delivered.
  It then wrote a stop and an envelope and exited 1.
  This is read from the loop log in the report; ten repeats of the test alone passed before the fix.
- Fix: before writing a stop, when `LoopSpec.EndedBy` reports an end and no signal has arrived, the loop waits up to 4 s for the signal (`internal/shedverbs/loop.go`).
- The 4 s bound is my choice, under the 5 s grace an end gives before SIGKILL; change it if another value is wanted.
- One row added to `TestLoop_TerminatingSignalIsMarkedInTheLoopLog` for the late delivery.

## Checks

`lym gate test --gate darn-write` exited 0 and `lym loom lint-comments` is clean.
The gate passed `internal/farmlive` on its budget re-run, with a budget notice; nothing in this fix touches that package.

## Left

Nothing.
