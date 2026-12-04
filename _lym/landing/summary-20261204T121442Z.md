# A farm run whose Go toolchain crashed judges no code and reruns here

A tier run on a farm machine could end because the Go compiler itself faulted,
as when `cmd/compile` died with `unexpected fault address` / `fatal error: fault` while it wrote an object file.
`lym gate test` then reported an ordinary failing tier, exit 1, and advised repeating it on the farm,
so the call's verdict was lost to a fault of that machine and nothing marked it as one.

## What changes

- `internal/gatecli/farmattempt.go`: `toolchainCrash` reads a finished farm attempt that failed without timing out and failed no test.
  It is a toolchain crash when its log holds a Go runtime fault line
  (`unexpected fault address`, `fatal error: fault`, `unexpected signal during runtime execution`, `[signal SIGSEGV`, `[signal SIGBUS`)
  beside a stack frame of the compiler, linker or assembler (`cmd/compile/internal/`, `cmd/link/internal/`, `cmd/asm/internal/`, `cmd/internal/obj`).
  Those packages are internal to the Go distribution, so a test binary's own fault never matches.
  `markToolchainCrash` then turns the attempt into a no-verdict result:
  a line naming the farm machine goes to stderr, the log and the causes,
  and the record gets outcome `no-verdict` and the new `toolchain_crash` field beside its `host`.
- The existing no-verdict path does the rest: the attempt keeps its own record, and the tier runs once more on this machine, whose result is the tier's.
  A budget re-run on the farm that crashes so reads as "it had no verdict" instead of a failure.
- `internal/gateslot/runlog.go`: `RunRecord.ToolchainCrash` (`toolchain_crash`, omitted when false).
- `internal/gatecli/report.go`: each `lym gate report` row counts such runs in `toolchain_crashes`, per host,
  so repeated faults of one machine show; they still count in `no_verdict_runs` and add nothing to the host's timings.
- Package docs of `gatecli` and `gateslot` state the new outcome and report column.

## Design decisions

- The retry runs on this machine, through the farm's existing one-rerun-after-no-verdict path, rather than on another farm machine:
  a call's farm is the one machine its listener holds, so this machine is the other one available.
- Only a fault with a toolchain frame counts.
  An `internal compiler error` without a fault, a deterministic compiler bug on the code, stays an ordinary build failure, since a rerun would repeat it.
  A run with a failing test or a timeout also stands, as it judged code.
- Checking the faulting machine's memory, toolchain and build cache is an operation on that machine, not a change to this repository, and is left to its operator;
  the new line and record name the machine to check.

## Tests

- `TestToolchainCrash` (tier 0): the compiler fault from the report is a crash, as is a linker's fatal signal;
  a test binary's own SIGSEGV, an internal compiler error with no fault, a run with a failing test, a timed-out run and a passing run are not.
- `TestMarkToolchainCrashNamesTheMachineAndJudgesNoCode` (tier 0): the line names the machine and lands on stderr, log and causes, and the record turns no-verdict with `toolchain_crash` set.
- `TestGateReport` gains a toolchain-crash record on the farm host, counted in both `no_verdict_runs` and `toolchain_crashes`.

## Merge danger

**Door:** two-way
**Blast radius:** gate
