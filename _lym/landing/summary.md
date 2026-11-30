# tmuxkit: an earlier run's leftover process no longer fails the package

A `testkit/tmuxrec` test run failed on leftover `tmux` and `bash` processes whose fixture paths were named after `internal/reedcli` tests.
Every listed cwd was marked `(deleted)`.
A leftover from an earlier test binary is now killed and reported without failing the package that happens to find it.

Closes #313

## Cause

`tmuxkit.Main` kills a package's tmux servers and the processes referencing its run directory only after `m.Run` returns.
A test binary that ends without returning, such as on a test timeout panic or a signal, skips that step,
and its servers and panes keep running.
A later start's `lymtemp` sweep then removes the dead binary's run directory.
A run directory's name is `r` plus four random characters, so a later binary can draw the same name.
The leftover scan matched processes by path alone, so that binary failed for processes it never started.

The report's evidence fits this mechanism: every listed cwd was `(deleted)`,
and `reedcli` reported `ok` in 0.337s in the same test run, so its tmux tests do not appear to have run there.
Which run left the processes, and whether it was killed, could not be established from what the report kept.

## Change

- `procStartTicks` reads a process's start time, in clock ticks since boot, from `/proc/<pid>/stat`.
- `Main` reads the test binary's own start time before the run and hands it to `afterRun`.
- The leftover scan marks each matched process that started before the test binary as an earlier run's,
  and passes that mark down to its matched descendants.
  `afterRun` kills each one and names it as a machine finding that leaves the exit code unchanged.
  A leftover of the current run is handled as before.
- The grace wait for leftovers to exit now waits only on processes of the current run.
- The package doc and `PATTERN-test-isolation` state the new rule.

## Design decisions

- The start time decides, not the `(deleted)` suffix of a cwd.
  A current-run process whose temp directory cleanup already removed also reads `(deleted)`,
  and a process matched only by its argv may have no such mark.
- A process whose start time cannot be read gets no mark from it, so the check fails closed.
- An earlier run's process is still killed: it references a path that now belongs to the current binary.
- A descendant is recognised only through an unbroken chain of matched parents.
  One that started after the current binary, and whose parent has exited or does not match the directory,
  still counts as the current run's.

## Tests

`TestAfterRun_ProcessOfAnEarlierRun` covers a process started before the run, a child it forks afterwards,
and a process started in the run's first tick, which still fails the run.
`TestProcStartTicks_FollowsTheUptimeClock` checks the start-time read against `/proc/uptime`,
and that `Main` kept the binary's own start time.

## To check by hand

- `procStartTicks` in `internal/testkit/tmuxkit/proc.go` needs a check independent of its own output:
  `TestAfterRun_ProcessOfAnEarlierRun` derives its run start from that same function,
  so a read of the wrong stat field would pass it.
  Confirm that `TestProcStartTicks_FollowsTheUptimeClock` in `tmuxkit_integration_linux_test.go` closes this,
  including its assumption that `/proc/uptime` and the stat start time both count in 1/100 s.

## Merge danger

**Door:** two-way
**Blast radius:** testkit
