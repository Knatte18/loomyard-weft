verdict: fixed

## Parent changes

## Fixes

- `95781f64e` fixes the fix review's finding on `56213ed33`: the rerun sentence at `internal/gatecli/doc.go` line 80 again limits the rerun to an exit of 128 plus a crash signal's number, so a run ended by SIGKILL or SIGTERM is not described as rerun; the file stays at 1000 lines and `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` passes.
- `ee2d4f4a5` fixes `TestTierTags_OneTierPerTestFile`: the tier2 test `TestRunnerCopiesTheCrashReportOfACrashedDotnetRuntime` moves unchanged from `internal/farmserve/runner_integration_linux_test.go`, whose other test is tier1, to `internal/farmserve/crashreport_integration_linux_test.go`.
- `56213ed33` fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/gatecli/doc.go` was 1001 lines; the two sentences on the crash exit code become one, so the file is back to 1000 lines.
