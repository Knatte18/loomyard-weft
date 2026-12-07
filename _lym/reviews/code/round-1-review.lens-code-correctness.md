```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness, the correctness of each function and branch the diff adds or changes.

**Each function or branch, the case I ran, and the result**

- **`dotnetSDKToolchain.settings(temp, _, toolchain)`**
  - Case: `temp="/r/tmp/x"` and a toolchain link, then `EvalSymlinks` failing.
  - Correct: `DOTNET_ROOT` falls back to the toolchain's own directory, and the dump name is `/r/tmp/x/dotnet-crash-%p`.
- **`dotnetSDKToolchain.crashReportPattern`**
  - Case: a crashed pid 7, which gives `dotnet-crash-7.crashreport.json`, and an older runtime that also writes the mini dump `dotnet-crash-7`.
  - Correct: only the `.crashreport.json` file matches.
- **`goEnvToolchain.settings` and `uvPythonToolchain.settings` with the new parameter order, and their empty `crashReportPattern`**
  - Case: `runSettings(home, temp, root, tc)`.
  - Correct: Go still reads `root` from the second parameter, and an empty pattern is skipped.
- **`runRequest`, the pattern collection and the copy after `RunAttempt`**
  - Case: a refusal or a `lymtemp` failure returns before the copy, which is correct since no temp directory exists and no command ran.
  - Case: a timeout, a non-zero exit, and a later command not run. Correct: each returns from `RunAttempt` and then copies.
  - Case: input ends (cancel). Correct: the copy is written and the result is dropped by `RunRunner`, which is harmless.
  - Case: main language Go with an extra dotnet toolchain. Correct: the patterns are `["", "dotnet-crash-*…"]`.
- **`copyCrashReportsToOutput`**
  - Case: no match. Correct: it returns nil and `omitempty` drops the field.
  - Case: a malformed pattern. Correct: only a programmer constant can cause it, and it panics.
  - Case: a failed output write. Acceptable: the error is logged and the name stays in the result.
  - Case: N matches. Not bounded, see finding 1.
- **`crashReportText`**
  - Case: an empty file. Correct: the opening line, then the end line.
  - Case: exactly 256 KiB, then 256 KiB plus 1 byte. Correct: the first is not cut, the second is cut to 262144 bytes and marked as cut.
  - Case: a directory matching the pattern. Correct: the read fails, the "could not be read whole" line is written, then the end line.
  - Case: content with no final newline. Correct: a newline is added.
  - Case: open fails. Opening line plus an error line, but no closing line, see finding 2.
  - Case: a FIFO matching the pattern. `os.Open` blocks, see finding 3.
- **`runFarmAttempt`, the crash-report branch**
  - Case: `!finished`. Correct: the result is zero and no line is written.
  - Case: a finished no-verdict run. Correct: the line is appended to the log from `noVerdictResult` and to its causes.
  - Case: `EndFallback`. Correct: it returns earlier, and the local run follows.
  - Case: a passing run whose child crashed on purpose. Harmless: causes are read only by the failure report.
  - Case: exit 134 under the VSTest counter. Correct: the new cause takes the place of the "no failing test … log holds the cause" line, and the line it adds names the reports in the output, so the pointer to the log is kept. `runnerCrash` and the rerun are unchanged.

**Findings**

1. **LOW, design, `internal/farmserve/runner.go`, `copyCrashReportsToOutput`.** Nothing bounds how many reports are copied or named.
   - Each report adds up to 256 KiB to the output, and on the caller's side the attempt's log buffer holds it in memory.
   - About 1,500 or more names push the encoded `RunResult` past `MaxFrameBytes`. `sendRunEnd` then drops the whole result, so the caller sees "the farm run ended with no result". That loses the exit 134 classification and the report names.
   - The run's own code controls the temp directory, so it can create any number of matching files. A realistic crash loop yields few, hence LOW.
   - Evidence: `internal/farmserve/connection.go:490` (the frame-size drop) and `internal/farmwire/conn.go:20` (`MaxFrameBytes = 64 << 10`).
2. **NIT, design, `internal/farmserve/runner.go`, `crashReportText`, the open-error branch.** When open fails, the copy gets its opening line and a "cannot be read" line, then returns early without the "end of the crash report" line.
   - The doc comment says a copy "opens and closes with a line naming it", so this path breaks that contract.
   - Evidence: the diff's `crashReportText`, at `if err != nil { … return text.Bytes() }` after `os.Open`.
3. **LOW, design, `internal/farmserve/runner.go`, `crashReportText`.** `os.Open` on a FIFO matching the pattern blocks forever, because no writer ever opens it.
   - The runner then never writes its result. It ends only when the server's `endRunner` kills the namespace once the caller gives up at its deadline, so a run that has ended waits out the full allowance with no result.
   - Only the run's own code can plant such a file. Matching only regular files (`Lstat` mode check) or opening with `O_NONBLOCK` would close it.
   - Evidence: `internal/farmserve/runsession.go:352-357` (`endRunner` kills the runner as its namespace's init).

No throwaway repositories were created.

**Tool calls**

1. `grep` of `runsession.go` and `gaterun/attempt.go`: to learn how a hung runner is ended and how `RunAttempt` starts. The reading manifest did not cover the runner's kill path.
2. `grep` of `.causes` in `gatecli`: to learn who reads `tierResult.causes`. The manifest held only the writers.
3. `failurereport.go:385-430`: to see how a new cause changes the failure report's fallback lines. This is one hop past the `causes` readers.
