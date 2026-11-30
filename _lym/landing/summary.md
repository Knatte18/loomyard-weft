# Dobby gives a run its next pass as soon as a pass moves it on

A batten pass ends after each row.
The dobby's planner ignores the pass's own status writes, and a pass exit is no file event,
so the loop in `internal/dobbyengine/loop.go` slept until its probe timer before giving the run another pass.
With `notice_probe_s` at its 30 s default, a run sat idle for the rest of that cycle at every pass boundary:
one run spent about 55 s of its 1m38s from start to Run-Shed in gaps of 10 to 23 s between rows.

## What changes

- The loop's wait wakes on the exit of a pass the dobby spawned, as it does on a watch event,
  under the same one-second floor.
  The wait selects over the exit channels of the passes in flight and keeps a received exit in its flight,
  so the tick it wakes reads that exit; no goroutine is added per pass.
- That tick gives the run its next pass when the exited pass moved the run on:
  it exited 0 and the run's producer or history length differs from when the pass was spawned.
  A refused continue pass also counts, so its owed full pass starts at once.
- The probe timer stays the fallback for changes the dobby did not cause.

## Design decisions

- A pass that yielded where the run stood starts no new pass.
  A run waiting at a row yields on every pass with exit 0,
  so giving a pass on every exit would spawn one about every second for the whole wait.
  Comparing the run's producer and history length with their values at spawn time tells a row that finished from a yield.
- A failed pass still waits for the probe tick before its retry,
  so a pass that keeps failing is not respawned every second.
- The exit is received inside the loop's own wait rather than by a forwarding goroutine.
  A forwarder would hand the exit on asynchronously,
  so a tick could miss an exit already delivered and tests that drive ticks directly would turn nondeterministic.

## Tests

- `TestRun_PassExitWakesTheLoop` runs the loop with a probe timer that never fires.
  A pass that moves the run on gives three passes over three ticks, none of them a probe tick.
  A pass that yields where the run stood wakes one tick and starts no further pass.
- `TestPlanPass` gains rows for the new trigger: a continue pass at Run-Shed, a full pass at another producer,
  and none for every verdict that does not act or a cancel under way.

The package doc of `internal/dobbyengine` and the dobby entry of `pattern/PATTERN-daemon-wakeups.md` now name the pass-exit wake.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
