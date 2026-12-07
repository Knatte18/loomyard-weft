# Farm: keep a crashed .NET runtime's crash report in the run's output

A .NET test run on a farm sometimes ends with exit 134 and nothing more than the runtime's own message:

```
Fatal error.
Internal CLR error. (0x80131506)
Aborted
```

It showed on the second, warm run of the C# fixture in `internal/gatecli`'s farm tests,
in two of five whole-package runs, and it does not reproduce on demand.
Its cause is still open: the farm's handling of the kept .NET toolchain,
two .NET farms of one test binary sharing the toolchain parent, or load on the host.
This change does not fix the crash.
It makes the next one name its cause: a crashed runtime now leaves a report of its threads' stacks,
and that report reaches the caller.

## Changes

- **`internal/farmserve`**: the dotnet-sdk toolchain kind sets the runtime's crash report settings over every run:
  `DOTNET_DbgEnableMiniDump`, `DOTNET_EnableCrashReport`, `DOTNET_EnableCrashReportOnly`, a mini dump type,
  and `DOTNET_DbgMiniDumpName` naming `dotnet-crash-<pid>` in the run's temp directory.
  A crashed runtime writes `dotnet-crash-<pid>.crashreport.json` there and no dump.
  The `serverToolchain` seam gains `crashReportPattern`, the glob of the reports a kind's runtime writes, empty for Go and Python.
  Its `settings` now also takes the run's temp directory.
- Once a run's commands end, the runner copies each report it finds into the run's output.
  A line naming the report opens the copy and another closes it, and the copy is cut at 256 KiB.
  The runner names the reports in the new `RunResult.CrashReports`.
- **`internal/farmwire`**: `RunResult.CrashReports` is new, so `ProtocolVersion` goes from 10 to 11.
- **`internal/gatecli`**: a farm attempt whose result names crash reports prints a line naming them,
  and keeps it in the run's log and among its causes.
  The existing handling of exit 134, a runner crash rerun on this machine, is unchanged.
- The package docs of `farmserve`, `farmwire` and `gatecli` say the same.

## Tests

- `TestRunnerCopiesTheCrashReportOfACrashedDotnetRuntime` (tier2, upkeep only) builds a C# program offline in a farm run.
  The program calls `Environment.FailFast`.
  It pins that the runtime writes its report from inside the runner's namespaces and seccomp filter,
  that the run exits 134, and that the output and the result carry the report.
- `TestRunSettings` pins the crash report settings of a .NET run.
- `TestRunFarmAttemptJudgesOnTheCallersSide` gains a row: the caller names the reports on stderr, in the log and among the causes.

## Design decisions

- **Diagnostics, not a fix.**
  The crash is intermittent and its cause unknown, so no test can fail before a fix.
  The change keeps what the next crash says, rather than guessing at a cause.
- **Report only, no dump.**
  A full or mini dump of a test host runs to tens of megabytes in a RAM-backed run.
  The JSON report carries the crashed thread's managed and native frames, which is what tells a CLR fault from a fault of the machine.
- **The settings live in the toolchain kind's Go code, not the language table's run settings.**
  The runner's glob must match the dump name the settings set, and one constant in `dotnet.go` holds both.
- **The report travels in the run's output, not in the result.**
  A result travels as one frame of at most 64 KiB, and a report can be larger.
  The output is already split into frames, and it lands in the run's log beside the runtime's own crash message.
- **No new run record field.**
  The caller's line names the reports, and the log that holds them is kept with the record.

## Merge danger

**Door:** two-way
**Blast radius:** farm
