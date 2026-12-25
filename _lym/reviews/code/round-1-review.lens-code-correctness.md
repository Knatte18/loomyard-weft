```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the committed diff, read-only.

**List: function or branch, case run, result**

`internal/gatecli/counters.go`
- `startInvocation`:
  - The second invocation starts after one that counted 12 tests. The counts baseline is 12 and `invocationError` is cleared. Correct.
  - The first invocation starts on a zero counter. Correct.
- `handle`:
  - `MSBUILD : error MSB1008: Only one project…` matches `errorWord` and is stored trimmed. Correct.
  - `    1 Error(s)` and an empty line do not match, so the stored line stays. Correct.
  - A last line with no newline is flushed by `finish` or `finishTierRun` before `Unparsed` is read. Correct.
- `Unparsed`:
  - No error line gives nil. Correct.
  - The first project passes and the second does not compile: discovered equals the baseline, so the second's line is returned. Correct.
  - The first project does not compile: the run stops there and its line is returned. Correct.
  - A failing middle project is the last one run. Correct.
  - The last invocation counted tests: nil, and its failed tests are listed instead. Correct.
  - The results file reads after the console and `replaceInvocation` sets the count to baseline plus the file's count. A file with no test leaves them equal, so the line shows. Correct.
  - The results file cannot be read: the console counts stand. Correct.
  - A run killed before its summary, while tests were running: see finding 1.

`internal/gatecli/failurereport.go`
- `tierFailedRun`:
  - A local MSB1008 run with nothing discovered shows the error line. Correct.
  - An empty log, or one with no error line, leaves `unparsed` nil and the old text prints. Correct.
  - The failure or unparsed lists are not empty: no fallback. Correct.
  - Tests were discovered and nothing was read: no fallback, as before. Correct.
  - A vet or guard run under `go-json`: its plain lines are already in `Unparsed`, so the fallback adds nothing. Correct.
  - A build failure or a refusal returns from `report` before `addFailedRuns`, so it never reaches this code. Correct.
  - One red copy of a `--copies` run is judged on its own record and log. Correct.
  - A log whose last error line the gate wrote itself: see finding 2.

`internal/gatecli/tiers.go`, `scopeInvocations`
- Two projects under dotnet give two invocations; one project gives one. Correct.
- Two targets under go stay in one invocation. Correct.
- `own` empty because every target is in a nested module: the size is `max(0, 1)`, so `slices.Chunk` does not panic and yields nothing. Correct.
- A command without `{targets}` under dotnet stays one invocation. Correct.
- `-C` with two projects runs both in that directory. Correct.
- Class terms go on every invocation, each marked partial. The only caller that sets them passes one project per run. Correct.
- `withRerootedTargets` rewrites each invocation's own slice, target by target, so splitting changes only how many lines it prints. Correct.
- One invocation fails: `runInvocations` stops with its exit code and later projects do not run, as for computed scopes. One timeout covers all. Correct against the goal's "the way the computed scopes do".
- `recordPass` with two projects: neither equals a two-project `all_targets`, so no whole entry is written. That is the safe side. Correct.
- Farm: the run is barred by its invocation count and stays local. Correct.

`internal/gatecli/nestedmodules.go`, `unrunNestedLine`
- Under dotnet the unrun map is empty, so it returns early. Under `none` the size is unchanged. Correct.

`internal/gatecli/scopekind.go`
- The new field is set for `ScopeDotnetProjects` alone, and an unset kind reads false. Correct.

**Findings**

1. NIT, `design`, `internal/gatecli/counters.go:817-826`.
   - Summary: a `vstest` invocation stopped while its tests run is treated as one that ran no test.
   - Case: console counting, and the tier's timeout kills the run after a passing test printed `error: …`. The count only rises on a summary line, so `Unparsed` returns that test's line under `its output:`.
   - The timeout cause is still printed above it, so the reader is not left without the real cause.
   - Evidence: `observeSummary` and `Unparsed` in `counters.go`; `reportLines` in `failurereport.go`. Found by reading, not run.

2. NIT, `design`, `internal/gatecli/failurereport.go:116-121`.
   - Summary: the fallback searches `result.log`, which also holds lines the gate itself wrote, so a local run can repeat a cause as output.
   - Case: a test host crashes with nothing discovered and no console error line, and the results file's message contains `error:`. `finishTierRun` writes that message to the log and to `causes`, and the fallback then lists it again under `its output:`.
   - It is a duplicate line, not a wrong cause.
   - Evidence: `internal/gatecli/tierrun.go`, the `resultsFileLines` loop in `finishTierRun`. Found by reading, not run.

I found no BLOCKING, MEDIUM or LOW defect in this lens.

**Tool calls**
1. Callers of `addFailedRuns` and `buildFailed`, every place that sets `terms`, and `recordPass` in `green.go`: my context had the subtract side of the green record but not the recording side. The search for `targetsIn` in this call found nothing.
2. `run.go:760-922`, `report`: to see which results reach `tierFailedRun`.
3. `targetsIn` and `rerootTarget` in `targetpath.go`, and `redfirstdotnet.go:85-175`: the re-rooting now runs per invocation, and this is the one caller that sets class terms.

I created no throwaway repository.
