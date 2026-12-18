# Count test process starts and polls in the test cost measurement

The test cost measurement counted the git processes, the kit-started processes and the `time.Sleep` time of a test binary.
It missed every program a test started with `os/exec` outside git and tmux, and every poll that waited on a timer.
This change counts both.

## What changes

- New kit `internal/testkit/execkit` with `Command` and `CommandContext`.
  Each returns the `*exec.Cmd` that `os/exec` would and counts one process through `costkit.CountProcess`.
  Both panic when the program is git, because the measurement already counts git from git's own trace events.
- New kit `internal/testkit/pollkit` with `Until(timeout, interval, done)`.
  It waits between checks in `time.Sleep`, which `costkit` samples as sleep time, so a poll counts.
- Test files across the module move from `exec.Command` and `exec.CommandContext` to the `execkit` calls.
  Polls and fixed waits that sat in a `select`, a ticker or a `<-time.After` move to `pollkit.Until` or `time.Sleep`.
  In `internal/dobbyengine/loop_test.go` the lock-release helper becomes `releaseLoopLockAfterProbeGrace`.
- `internal/testcover/spawnscan.go` treats a `go` command built through `execkit` like one built through `os/exec`,
  so a test that runs `go` through the kit is still judged as out of process.
- The package docs and patterns state the new boundary: `costkit`, `testkit`, `testcost`, `PATTERN-test-isolation.md` and `PATTERN-test-speed.md`.
  `execkit` joins the kits exempt from the `os/exec` ban, and the `tier0` no-spawn rule bans its calls too.

## Design decisions

- The in-package tests of `internal/proc` keep `os/exec`.
  `execkit` imports `costkit`, which imports `internal/proc`, so those tests cannot import the kit.
  The network module's tests keep it too.
- Still uncounted: a process that code under test starts, and a timer wait inside a `select` or channel receive.
  Examples are a timeout that passes only on failure, and a window a test waits out to see nothing happen.
  CPU time stays the measure of those.
- A command counts once it is built, as one process, whether or not the test goes on to run it.

## To check by hand

- Package process and sleep counts rise over their ratchet baselines now that more operations count.
  No baseline file is in this diff, so check that the ratchet baselines are raised through its stated step.
- In `internal/dobbyengine/loop_test.go`, `loopLockHoldTime` is a literal 600ms.
  A runtime check compares it with `lock.ProbeGrace`, so a change to the grace fails the test instead of following the hold.
  Check whether deriving the hold from the grace is worth the `tier0` sleep scan's limit to literal durations.

## Merge danger

**Door:** two-way
**Blast radius:** testkit
