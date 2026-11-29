# Gate test runs get a low CPU priority and write no core dumps

Two side effects of `lym gate test` on a desktop machine motivate this.
Its test processes ran at nice value 0, the same as the desktop, the browser and a user-space key remapper, and input arrived in bursts while they saturated the CPU.
The machine also logged hundreds of core dumps of `dash` a day, each waking `systemd-coredump` and the desktop's crash handler.
The rows of `TestExitCodeOf` that run `kill -ABRT $$` and `kill -SEGV $$` crash a shell on purpose.

This change turns core dumps off in the tier and build shells and lowers the CPU priority of a run.
**It does not solve the input lag on Linux:** the nice value does not reach programs in other cgroups (see Design decisions).

## What changes

- A tier's and the build's shell is now built by `newShellChild`, in `internal/gatecli/child_unix.go` and `child_windows.go`.
- On Unix the shell command opens with `ulimit -c 0`.
  Every process the shell starts inherits the zero core file size limit, so a child ended by a core-dumping signal writes no core dump.
- On Unix, `runTiedChild` sets the nice value of the shell's process group to 10 right after the start, through `setpriority(PRIO_PGRP)`.
  Processes already in the group get the value, and later ones inherit it.
- The `go build` of a prebuilt `lym` and the `go list` that expands a tier's package pattern get the same priority.
  On Unix that `go list` also runs in a process group of its own, which a cancel kills;
  on Windows a cancel kills the `go list` process alone.
- On Windows each of these starts in the below-normal priority class, which its children inherit.
- The `lym gate test` process itself keeps its priority.

## Design decisions

- The crash tests keep SIGABRT and SIGSEGV.
  They pin the exit codes of crash signals, which SIGTERM or SIGKILL cannot give, so the core limit is set on the shells instead.
- The priority is set on the process group after the start, not by a `nice` or `renice` wrapper.
  `setpriority` sets an absolute value, while `renice -n` is absolute on util-linux and relative under POSIX.
- A failed `setpriority` is logged at debug level and the run goes on.
  A group already at a higher nice value keeps it, since an unprivileged process may not lower one.
- On Linux the nice value orders the run only against processes of its own cgroup.
  For a run with no memory cap that cgroup also holds the session that started the verb.
  Sibling cgroups share the CPU by `cpu.weight`, so a desktop program in another cgroup gains no priority over the run.
- No scope with a low `CPUWeight` is started, because moving an uncapped run into one would take it out of the pane scope's memory cap.
  The open choices are a low `CPUWeight` on every pane scope (agent sessions then yield too),
  a separate low-weight scope with its own memory limit for tier and build shells, or accepting the limit as it is.
- A process that leaves its process group before the priority is set keeps its own.

## Tests

`TestTierAndBuildShellsRunAtLowPriorityWithCoreDumpsOff` runs a tier command and a build command at a nice value above the test process's own.
It expects a child of each shell to hold that value, and each shell's command line to open with `ulimit -c 0`.
A third row expects the default of 10 and is skipped in a test process already at 10 or higher,
which includes one run by `lym gate test` built from this change.

## To check by hand

- The nice value does not cross cgroups, at `lowerGroupPriority` in `internal/gatecli/child_unix.go`.
  Programs such as the key remapper or the browser in their own cgroups get no priority over a run.
  Decide whether that is acceptable or needs one of the `CPUWeight` choices above, and check input lag under a saturating run.
- Priority of the `go` commands, at `prebuildLym` in `internal/gatecli/prebuild.go` and `expandPackages` in `green.go`.
  Both are lowered through `runAtLowPriority` in `child.go`, and no test fails if that lowering is removed.
  Check with `ps -o nice=,args=` during a run that the `go build` and the pattern `go list` hold nice value 10 or higher.
  The other `go list` runs of a call, such as those in `internal/impactset` that derive its scope, still run at the caller's priority.
- The priority test, `TestTierAndBuildShellsRunAtLowPriorityWithCoreDumpsOff` in `internal/gatecli/tierrun_spawn_test.go`.
  Under `lym gate test` the test process itself inherits the lowered priority and the zero core limit.
  Check that its injected nice value and its command-line assertion fail when the lowering or the `ulimit` prefix is removed;
  the default of 10 stays unpinned wherever its row is skipped.
- No test reads the priority class of a Windows shell.
- No core dump count was taken after the change.
  `coredumpctl list` after a full test run would show whether any `dash` dumps remain.

## Merge danger

**Door:** two-way
**Blast radius:** gate
