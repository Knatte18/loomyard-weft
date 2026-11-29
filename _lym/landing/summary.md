# Gate test shells run at low CPU priority and write no core dumps

While a `lym gate test` tier saturates the CPU, its test processes ran at nice value 0, the same as the desktop, the browser and a user-space key remapper that relays every input event.
Input then arrived in bursts.
The same runs left hundreds of core dumps of `dash` a day, each waking `systemd-coredump` and the desktop's crash handler.
`coredumpctl info` names the source: `sh -c 'kill -ABRT $$'` and `sh -c 'kill -SEGV $$'`, the rows of `TestExitCodeOf` that crash a shell on purpose to pin the crash exit codes.

## What changes

- A tier's and the build's shell is now built by `newShellChild`, one constructor per platform in `internal/gatecli/child_unix.go` and `child_windows.go`.
- On Unix the shell command opens with `ulimit -c 0`.
  Every process the shell starts inherits the zero core file size limit, so a test that ends a child with a core-dumping signal writes no core dump.
- On Unix, `runTiedChild` sets the nice value of the shell's process group to 10 right after the start, through `setpriority(PRIO_PGRP)`.
  The group holds every process the shell forked by then, and every later process inherits the value.
- On Windows the shell starts in the below-normal priority class, which its children inherit.
- The gate verb process itself, and every other program, keep their own priority.

## Design decisions

- The crash tests keep SIGABRT and SIGSEGV.
  Their point is the exit code of a crash signal, which SIGTERM or SIGKILL cannot give, so the core limit is set where the gate starts its children instead.
- The priority is lowered on the process group after the start, not by a `nice` or `renice` wrapper.
  `setpriority` sets an absolute value, while `renice -n` is absolute on util-linux and relative under POSIX, so a wrapper would give different values on different hosts.
  The group call also reaches whatever the shell forked between its start and the call.
- A failed `setpriority` is logged at debug level and the run goes on.
  A group already at a higher nice value, such as a gate started under `nice`, keeps it, since an unprivileged process may not lower one.
- Bound: a process that leaves the shell's process group before the call keeps its priority.

## Tests

`TestRunTierStartsItsShellAtLowPriorityWithCoreDumpsOff` runs a tier command whose child shell prints its core file size limit and its own nice value, and expects `0` and `10`.
Before the change it reads the gate's own values.

## Merge danger

**Door:** two-way
**Blast radius:** gate
