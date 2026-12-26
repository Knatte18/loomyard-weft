# Give a killed fixture process its own time limit to disappear

`waitForFixtureProcessesToExit` in `internal/loomcli/smoke_helpers_test.go` used its `patience` argument
both as the time a process may run before it is killed,
and as the time a killed process has to disappear before the cleanup fails the test.
A caller that passes a short `patience` to get a quick kill therefore also gave the killed process very little time.
This is the likely cause of a one-off failure of
`TestWaitForFixtureProcessesToExit_KillsWhatOutlivesItsPatienceAndAPusherAtOnce/APlainProcessAfterItsPatience/fixture`,
which passes 100 ms: a loaded machine can take longer to remove a killed process.
The cause was read from the code, and the failure was not reproduced.

Every killed process, a pusher included, now has `fixtureProcessPatience` from its own kill to disappear,
whatever `patience` the caller passes.
`patience` still sets how long the first wait lasts before running processes are killed.
The wait after such a kill now lasts `fixtureProcessPatience` instead of `patience`,
so a process that appears after the kill may run that long before it is killed too.
Pushers are still killed at once.
The failure message names only the processes that have outlived that limit.
The change is to test code only and adds no test for the new limit.

To check by hand:

- In `waitForFixtureProcessesToExit`, check that a killed pusher gets its own time limit to disappear,
  counted from its own kill and not from the wait for other processes.
- In the same function, pushers that keep appearing and vanishing now hold the cleanup open
  for as long as each scan finds one, since none of them outlives its limit.
  Before, the cleanup failed the test once its wait ran out with no other process left to kill.

## Merge danger

**Door:** two-way
**Blast radius:** loomcli
