# Farm: keep a crashed .NET runtime's crash report in the run's output

A .NET test run on a test farm now and then aborts with `Internal CLR error. (0x80131506)` and exit 134,
leaving nothing that shows the cause.
This change adds diagnostics so that the next occurrence does.
It does not fix the crash, whose cause is still unknown.

- A .NET farm run sets the runtime's crash report settings:
  a crashed runtime writes a JSON report of its threads' stacks in the run's temp directory.
- Once the run's commands end, the farm runner copies each report into the run's output
  and names it in the new `RunResult.CrashReports` field.
- The caller prints a stderr line naming the reports, and keeps that line in the run's log and causes.

## Design decisions

- Only the report is asked for, no dump.
  A runtime too old for the report-only setting writes a mini dump too.
- The runner copies reports whatever the run's exit code is.
- The copy is bounded: 16 reports per run and 256 KiB per report.
  The count bound keeps the result within its one wire frame.
  The output says how many reports were left out and which one was cut.
- The runner opens a matching path only when it is a regular file, since the run's code owns the temp directory
  and opening a FIFO there would block the runner.
- `farmwire.ProtocolVersion` goes from 10 to 11 for the new field.
  A farm on the old protocol gets no run until it has taken the new farm server build, which the listener sends it.
- The `farmlisten` tests now take the expected version from `farmwire.ProtocolVersion`.

## To check by hand

- The intermittent crash was not reproduced, so no report of an `Internal CLR error` has been seen.
  The integration test `TestRunnerCopiesTheCrashReportOfACrashedDotnetRuntime` provokes a crash with
  `Environment.FailFast` instead.
  On the next real occurrence, check that the report is there and holds the stacks.
- That test, in `internal/farmserve/runner_integration_linux_test.go`, requires the text between the copy's
  opening and closing lines to be valid JSON, but does not check that the JSON holds the stacks.
- No test covers the non-regular-file case or either bound on the copy.

## Merge danger

**Door:** two-way
**Blast radius:** farm
