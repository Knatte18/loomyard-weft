# gatecli: a farm run whose Go toolchain crashed judges no code

A Go compiler segfault on a farm machine used to surface as an ordinary tier failure: exit 1, no test counted, and advice to repeat the tier on the farm.
Nothing marked it as a fault of the machine, and a caller allowed one farm call lost its proof.

A farm attempt now has no verdict when a Go toolchain program crashed in it.
It takes the same path as the other no-verdict attempts, so it keeps its own record and is rerun once on local slots.
The line it prints names the farm machine and the fault marker found in the output.
Its record carries the new `toolchain_crash` field, with the machine in `Host`, so repeated faults of one machine can be counted.

Closes #393

## What changes

- `toolchainCrash` in `internal/gatecli/farmattempt.go` recognises the crash.
  It applies only to a failed run that did not time out and failed no test.
  The log must hold a Go fault marker (`unexpected fault address`, `fatal error: fault`, `unexpected signal during runtime execution`, `[signal SIGSEGV` or `[signal SIGBUS`).
  The trace that follows the marker must hold a frame of the compiler, linker or assembler.
- `markToolchainCrash` turns the result into a no-verdict one: outcome `no_verdict`, `ToolchainCrash` set, test counts and launches cleared, and the line written to stderr, the log and the causes.
- `gateslot.RunRecord` gains `ToolchainCrash` (`toolchain_crash`, omitted when false).
- `lym gate report` gains a `toolchain_crashes` field on each row.
  A crash counts there and in `no_verdict_runs`, on the row of the host that faulted, and in no other total.
- The `gatecli` and `gateslot` package docs and `farmdoc.go` describe the new behaviour.

## Design decisions

- The trace is scoped to the fault: it runs from the marker to the next package header (`# `) or package result line (`FAIL\t`, `ok  `).
  A test binary's own fault, followed by another package's output that quotes a compiler frame, is therefore not read as a toolchain crash.
  Toolchain packages are internal to the Go distribution, so no frame of the code under test matches.
- A failing test, a timeout or a zero exit code rules the match out, so a real failure is never relabelled as infrastructure.
- The retry is the existing rerun on local slots that every no-verdict farm attempt gets.
  The change adds no retry on another farm machine.
- Checking septim's memory, toolchain and build cache, which the issue also asks for, is machine work and not part of this change.

## To check

- The detection is covered by the unit table `TestToolchainCrash`.
  The attempt-level crash path of `runFarmAttempt` (`internal/gatecli/farmattempt.go`) has one test only,
  the Linux integration row `a Go toolchain crash is no verdict and names the machine`.
  Check that this row covers the path enough, and that it runs in a farm tier.
- Check septim by hand: memory, the Go toolchain and the build cache.
  The recorded `toolchain_crash` rows in `lym gate report` show whether it faults again.

## Merge danger

**Door:** two-way
**Blast radius:** gate
