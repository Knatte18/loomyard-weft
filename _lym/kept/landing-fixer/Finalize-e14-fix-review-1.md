verdict: rejected

## Findings

- `56213ed33`, `internal/gatecli/doc.go` line 80: the merged sentence says a run is rerun when it "exits 128 plus a signal number", which drops the word "crash" the old text had.
  The code reruns only on the signals in `gaterun.CrashSignals` (SIGABRT, SIGILL, SIGTRAP, SIGBUS, SIGSEGV, SIGFPE), through `gatecli/tierrun.go:652`.
  A run ended by SIGKILL or SIGTERM is not rerun, yet the new wording says it is.
  The trailing "a shell's code for a crashed runtime" names the cause but does not limit the condition.
  To fix it and keep the file at 1000 lines, restore the limit in the same sentence, for example:
  "The second is a run with no failing test that exits 128 plus a crash signal's number, as a shell reports a crashed runtime."
  The other commit, `ee2d4f4a5`, moves `TestRunnerCopiesTheCrashReportOfACrashedDotnetRuntime` unchanged to a file of its own and needs no change.
