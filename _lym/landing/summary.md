# Stop core dumps from gate shells; add per-call test counts to report

## What changes

**Core dumps.**
Tests that crash a shell with SIGSEGV or SIGABRT on purpose were still waking systemd-coredump and the desktop's crash handler.
The shells ran under `ulimit -S -c 0`, and the kernel does not enforce a limit of 0 for a core dump piped to a helper.
At a soft limit of exactly 1 byte, the kernel aborts the dump before any helper starts.
Tier and build shells now start under that limit.

**Test counts in `lym gate report`.**
The report gave runs and times but no pass or fail counts.
It now has a `calls` list, oldest first, with one entry per call id:
slug, gate key, start, and the discovered, passed, failed and skipped tests of its tier runs.
The counts come from the existing run records.
Inside a hub those live in the hub's gate run directory, so they remain readable after a task worktree is removed.

## Design decisions

- A shell's `ulimit` counts in 512-byte blocks and cannot express 1 byte.
  `gaterun.NewShellChild` therefore lowers the soft limit of the `lym` process itself, and the shell inherits it.
  The setting is process-wide, so every child started afterwards inherits it too.
- The limit is the hard limit when that is below 1 byte.
  The hard limit is unchanged, so a child may raise its own soft limit again.
- A failure to set the limit is logged at debug level and does not fail the run.
- In `calls`, a tier's rerun replaces its first attempt, while `rows` still counts both.
  The replaced attempt still counts toward the call's start time.
- Abandoned, no-verdict and build records add nothing to a call's counts, and records without a call id belong to no call.

## To check by hand

The tests check the limit that a shell's child holds, not that a crash starts no helper.
To confirm that on a systemd machine, run a gate whose tests crash a child on purpose,
then check that `coredumpctl list` shows no new entry for it.

## Merge danger

**Door:** two-way
**Blast radius:** gate
