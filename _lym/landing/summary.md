# tmuxkit: an earlier run's leftover process no longer fails the package

A `testkit/tmuxrec` test run failed on leftover `tmux` and `bash` processes whose fixture paths were named after `internal/reedcli` tests.
Every listed cwd was marked `(deleted)`.

## Cause

`tmuxkit.Main` kills a package's tmux servers and the processes referencing its run directory only when `m.Run` returns.
A test binary that ends without returning, killed by a test timeout panic or a signal from its runner, skips that step.
Its servers and panes keep running.
The next start's `lymtemp` sweep then removes the dead binary's run directory, since the OS has released its lock.
A run directory's name is `r` plus four random characters, so a later binary can draw the same name.
That binary's leftover scan matched the earlier binary's processes by path alone: the tmux config path in argv, or a cwd under the directory.
It killed them and failed a package that never started them.

The `reedcli` processes in the report came from such a binary of an earlier run on the machine.
`reedcli` passed in the same gate run because its own binary ended normally there.
Which earlier run was killed is not recorded anywhere the report kept.

## Change

- `procStartTicks` reads a process's start time, in clock ticks since boot, from `/proc/<pid>/stat`.
- `Main` reads the test binary's own start time before the run and hands it to `afterRun`.
- The leftover scan marks each matched process that started before the test binary as an earlier run's.
  No test of the current run can have started such a process.
  `afterRun` kills it and names it as a machine finding that keeps the exit code.
  A process of the current run still fails the package as before.
- The grace wait for leftovers to exit waits only on processes of the current run;
  an earlier run's process never exits on its own.
- The package doc and `PATTERN-test-isolation` state the new rule.

## Design decisions

- The start time decides, not the `(deleted)` suffix of a cwd.
  A process of the current run whose cwd is a test's temp directory that cleanup already removed also reads `(deleted)`,
  and a process whose cwd lies outside the directory but whose argv names it shows no cwd mark at all.
- A process whose start time cannot be read counts as one of the current run, so the check fails closed.
- An earlier run's process is killed as well as reported: its run directory is gone and no live binary owns it.

## Tests

`TestAfterRun_ProcessOfAnEarlierRun` starts a process in a run directory and calls `afterRun` with a run start one tick after that process's own.
It checks that the exit code stays 0, the output is exactly the machine finding naming the pid, cwd and argv, and the process is killed.
The existing leftover test still checks that a process of the current run fails the package.

## Merge danger

**Door:** two-way
**Blast radius:** testkit
