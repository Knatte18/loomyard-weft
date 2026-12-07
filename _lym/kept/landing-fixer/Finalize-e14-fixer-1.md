verdict: fixed

## Parent changes

## Fixes

- `ee2d4f4a5` fixes `TestTierTags_OneTierPerTestFile`: the tier2 test `TestRunnerCopiesTheCrashReportOfACrashedDotnetRuntime` moves unchanged from `internal/farmserve/runner_integration_linux_test.go`, whose other test is tier1, to `internal/farmserve/crashreport_integration_linux_test.go`.
- `56213ed33` fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/gatecli/doc.go` was 1001 lines; the two sentences on the crash exit code become one, so the file is back to 1000 lines.
