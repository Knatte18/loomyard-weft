# Gate shells wake no crash handler; gate report lists per-call counts

## Core dumps from deliberately crashed shells

Two integration tests end a shell on purpose, with `sh -c 'kill -SEGV $$'` and `sh -c 'kill -ABRT $$'`:
`internal/gatecli/exitcode_integration_test.go` and `internal/gaterun/attempt_integration_test.go`.
`coredumpctl` lists every such shell as a crash of `/usr/bin/dash` with storage `none`,
and each one still started systemd-coredump and the desktop's crash handler.

The cause: every tier's and build's shell opened with `ulimit -S -c 0`.
With `core_pattern` piping to systemd-coredump, the kernel does not enforce a core limit of 0;
the helper still starts, logs the crash and hands it on.
Only a limit of exactly 1 byte makes the kernel abort the dump before it starts any helper,
and a shell's `ulimit` counts in 512-byte blocks, so a shell cannot set that limit.

`gaterun.NewShellChild` now sets the calling process's own soft core limit to 1 byte, or to its hard limit when that is lower,
before it builds the shell's command, and drops the `ulimit` prelude, which would have set the limit back to 0.
The shell and everything it starts inherit the limit.
The hard limit stays as it was, as before.
The farm already runs under a limit of 1 and its seccomp filter keeps it there, so farm runs do not change.

`TestTierAndBuildShellsRunAtLowPriorityWithCoreDumpsOff` now reads a shell child's limits from `/proc/self/limits`,
since `ulimit` shows 1 byte as 0 blocks, and wants a soft limit of 1.
It first lowers the test process's own soft limit to 0, so an inherited limit never satisfies it.

## Per-call test counts in `lym gate report`

Each tier run record already carries its discovered, passed, failed and skipped counts,
and inside a hub those records sit in the hub's gate run directory, not the task worktree, so they outlive a worktree's teardown.
The report printed only runs and times, so the counts could not be read back.

`lym gate report` now adds a `calls` list: one entry per call id, with the call's slug, gate key, earliest start and summed counts,
sorted by start and then id.
A record counts toward a call exactly where it counts toward a row's tier runs, carried tiers or partly carried tiers;
an abandoned, no-verdict or build record adds nothing.
Records from before call ids existed appear in no call.
`--slug` and `--since` filter the calls as they filter the rows.

## Design decisions

- The core limit is set on the gate process itself rather than per child, because Go's process attributes carry no rlimit,
  and setting it on a started shell would race the shell's first fork.
  A side effect is that every process the gate starts afterwards, such as `git`, writes no core dump either.
- The report needed no new recording: the counts were already written where the report reads.

## Merge danger

**Door:** two-way
**Blast radius:** gate
