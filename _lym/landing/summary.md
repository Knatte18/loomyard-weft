# gate test: filter any tier's test, show all findings, name memory hogs

`lym gate test` now lets a call select one test of any tier, an `[Explicit]` one included.
Its failure report and memory-kill line show what a reader needs to place the fault in one run.

Closes #326
Closes #332
Closes #338
Closes #347

## What changes

- **Tmux tier outside the `go` scoper (#326).**
  A run agent's call of `gateslot.TmuxTier` that names no package is refused only under the `go` scoper,
  and only when that tier's command takes targets.
  Under any other scoper tier 2 is an ordinary tier, so a filter after `--` alone selects one of its tests.
  The refusal moved from `flagShapeRefusal` to `tmuxTierRefusal` in `internal/gatecli/run.go`, which reads the loaded config.
  `cappedCall` in `detachfront.go` skips such a call, so the in-process run, which knows the strand, refuses it.
- **`--filter` replaces the tier's filter (#332).**
  `filterArgument` in `internal/gatecli/tiers.go` renders each `--filter` after `--`, or the tier's `filter` when there is none.
  NUnit runs an `[Explicit]` test only when every part of the expression selects it,
  so the tier's category filter ANDed with a name filter selected nothing.
  Class terms from a narrowed scope are still ANDed in.
  `docs/dotnet-hub.md`, the `gatecli` doc and the verb help say so.
- **No silent cut of a failure's lines (#338).**
  The per-failure cap of eight lines is gone from the counters, which now keep up to `failureReportLines` lines and count the rest in `runFailure.dropped`.
  `renderFailureReport` shows every kept line while all failures shown whole fit the report's 80 lines.
  Otherwise each failure shows its first `failureShownLines` (eight) and a `... N more lines of this failure; ...` line says where the rest is.
  `gateslot.ReportedFailures` skips that line when it reads a report back,
  and `runplan.ParseVerifyRun` keeps the head of a reported failure's lines instead of the tail.
  The TRX reader counts the lines it drops the same way.
- **Over-limit memory kill names its holders (#347).**
  The kill line in `internal/gaterun/memoryguard.go` says subprocesses count toward the limit,
  splits the tree's memory between the binary and the processes it started,
  and names up to three executables by memory with their process counts.
  The way forward says to look in the binary or in the processes it starts.

## Design decisions

- A caller's `--filter` replaces the tier's filter instead of being excluded only for explicit tests:
  the caller names the tests to run, and a second `--filter` is refused by `dotnet test` anyway.
- The failure report switches to eight lines per failure only when the whole report would pass its bound,
  so a short report is never truncated and a long one still shows every failure.
- The tmux-tier refusal depends on the scoper and the tier's command instead of the tier number alone.

## To check by hand

- No run against a real .NET hub was made: an `[Explicit]` class selected through `--tier 2 -- --filter ...` is covered by command-rendering tests only.
- The over-limit kill line was exercised through unit tests on process trees, not through a real kill.
- `cappedCall` leaves a run agent's tmux-tier call without a package to the in-process run;
  check that the refusal still reaches an agent that goes through the detached front.
- The `runplan` verify tail now keeps the head of a reported failure's lines;
  check that a failure with a hidden-lines marker reads sensibly there.

## Merge danger

**Door:** one-way
**Blast radius:** gate

The failure report gains a line shape, `... N more lines of this failure; ...`, which `gateslot.ReportedFailures` and `runplan.ParseVerifyRun` read back from run logs.
A revert leaves logs written in that shape for readers that do not skip it.
The change spans `gatecli`, `gaterun`, `gateslot` and `runplan`.
