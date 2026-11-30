# Dobby gives a run its next pass as soon as one moves it on

A batten pass ends after a row, and nothing woke dobby's loop when it did.
A pass exit is no file event, and `planPass` ignores the status writes the pass itself made,
so the next pass waited for the probe timer.
A run could therefore sit idle for up to `notice_probe_s` (30 s by default) between two rows.

The loop now also wakes when a pass dobby spawned exits, as it does on a watch event,
and that tick starts the next pass if the run is due one.
The probe timer remains the fallback for changes dobby did not cause.

## Design decisions

- **Only some exits give a pass.**
  The exit counts when the pass exited 0 and the run's producer or history length differs from what it was at spawn,
  or when the pass refused to continue the run.
  A pass that yielded where the run stood gives none, so a run waiting at a row is not passed on every wake.
  A failed pass gives none either, even if it moved the run.
  The exit does not override the other conditions in `planPass`.
- **First passes and resumes of parked runs count too.**
  A resume is compared with the run as it was when resumed.
  A first pass has no earlier run to compare with, so it is compared with an empty producer and a zero history length.
- **Wakes keep the one-second floor.**
  An exit that arrives sooner waits out the rest of the second.
  Unlike a watch event received meanwhile, it is not dropped.
  An exit also resets the idle backoff of the timer, as an event does.
- **An exit read is kept until it is planned**, so a tick that fails in between leaves it for the next one.
- **The wait uses `reflect.Select`**, because the set of exit channels in flight varies from tick to tick.

`TestRun_PassExitWakesTheLoop` runs the loop with a probe timer that never fires,
so the next pass can only come from the exit.
`TestDrivePasses_PauseLiftResumesTheHandBack` now expects a continue pass on the tick that reads the exit of the lift's
full pass, and another on the following probe tick.
`pattern/PATTERN-daemon-wakeups.md` and the package doc describe the new wake.

## To check by hand

- No real run was timed with this change, so check the gaps between the rows in `lym batten status`.
- Test coverage of the exit-code arms of the condition that sets `passTrigger.Advanced`, in `triggerFor`
  (`internal/dobbyengine/passes.go`).
  `TestRun_PassExitWakesTheLoop` has cases for a refused continue, exit 0 with and without movement, and a failed pass;
  check that they pin each arm.
- The `Root-Cause:` commit trailer of this bug fix, in the branch's commit messages.
  Check that it names the defect the diff removes: no wake on the exit of a pass dobby spawned.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
