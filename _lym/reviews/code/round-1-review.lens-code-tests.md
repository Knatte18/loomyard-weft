```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Critical behaviours and the tests that pin them**

1. A .NET run's settings turn on the crash report and point its name at the run's temp directory (`internal/farmserve/dotnet.go` `settings`).
   - Pinned by the `TestRunSettings` row `DotnetRootIsTheDirectoryOfTheProgramTheLinkResolvesTo` (`internal/farmserve/language_test.go:182-183`). It checks `DOTNET_DbgEnableMiniDump=1`, `DOTNET_EnableCrashReportOnly=1` and `DOTNET_DbgMiniDumpName`.
   - `DOTNET_EnableCrashReport=1` is covered only end to end: without it the integration test below finds no report.
2. The dump name the settings set matches the runner's glob, so a crashed runtime's report is found.
   - Pinned by `TestRunnerCopiesTheCrashReportOfACrashedDotnetRuntime` (`internal/farmserve/runner_integration_linux_test.go:598`), which asserts exit 134 and exactly one report named `dotnet-crash-<pid>.crashreport.json`.
3. The runner names the reports in `RunResult.CrashReports`.
   - Pinned by the same integration test.
4. The runner copies the report's text into the run's output.
   - Only partly pinned. The integration test asserts the opening and closing lines (`runner_integration_linux_test.go`, the `for _, want := range` loop) but never that any of the report's body sits between them. See finding 1.
5. The wire field name `crash_reports` is fixed.
   - Pinned by the `TestDecodePairing` row (`internal/farmwire/pairing_test.go:205`).
6. The caller prints a line naming the reports and keeps it in the log and among the causes (`internal/gatecli/farmattempt.go:690-696`).
   - Pinned by the new row `the crash reports of a crashed runtime are named` in `TestRunFarmAttemptJudgesOnTheCallersSide` (`internal/gatecli/farmattempt_test.go:146-159`).
7. The 256 KiB cut, the unreadable-report text, a write failure, and an empty pattern for Go and Python.
   - No test. None of these is critical as the lens defines it, so this is no finding.

**Narrow tests**
`TestRunnerCopiesTheCrashReportOfACrashedDotnetRuntime` is new, but it doesn't belong in `TestRunnerMode`. That test is tier 1 and runs only Go, while the new one needs `dotnet` on PATH, tier 2 and upkeep only. The other two additions are a row in an existing table and an entry in an existing list. No finding.

**Findings**

1. **MEDIUM**, class `design`.
   - Location: `internal/farmserve/runner_integration_linux_test.go`, `TestRunnerCopiesTheCrashReportOfACrashedDotnetRuntime`, the output assertions.
   - Summary: the test passes even if the copy drops the report's body. It checks only the two lines the runner itself writes around the copy, not any text from the report.
   - Why it matters: the copied body is the diagnostic data the task exists to keep. If `crashReportText` lost it (say the `text.Write(content)` line went, or a regression made `ReadAll` return nothing), the test would still pass.
   - Evidence: `crashReportText` in `internal/farmserve/runner.go` writes the opener, then `content`, then the closer. The test's `want` list at `runner_integration_linux_test.go` (after `completedRun`) holds only the opener and the closer.
   - Fix: assert that the output holds text the report always carries between the two lines, for example the `FailFast` message `farm crash report probe`, which the runtime records in the report. Alternatively, assert that the output holds a non-empty body between the opener and the closer.

Tool calls:
- grep of `runner_integration_linux_test.go` test names, tiers and dotnet requests, plus a list of farmserve tests that name dotnet. My context lacked the file's other tests, which I needed to judge whether a broad test could hold the new one.

I created no throwaway repositories.
