---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Fixer report, round 1

All three findings touch `internal/gatecli/farmattempt.go` or its tests, so they form one group and one commit: `5ff1fda18`.

## Changes

- F1: added the row "a Go toolchain crash is no verdict and names the machine" to `runAttemptRows` in `farmattempt_integration_linux_test.go`.
  It runs `checkNoVerdict` and then asserts `ToolchainCrash`.
  Deleted `TestMarkToolchainCrashNamesTheMachineAndJudgesNoCode` from `farmattempt_test.go`; `TestToolchainCrash` stays.
  The commit carries a `Loosened-Check` trailer for the deleted test, since the row does not assert `causes` or the log text.
- F2: `toolchainCrash` now checks, for every occurrence of each fault marker, that the trace from the marker holds a toolchain frame.
  A new helper `faultTrace` cuts the trace at the next `# `, `FAIL\t` or `ok  ` line.
  Added a `TestToolchainCrash` row: a test binary's `[signal SIGSEGV` trace, a `FAIL` line, then another package's output quoting `cmd/compile/internal/gc.Main`, with want `""`.
- F3: `markToolchainCrash` zeroes `Discovered`, `Passed`, `Failed`, `Skipped` and sets `Launches` to nil.
  The new F1 row prints a go-json pass event before the crash lines, so the record starts with `Passed` 1, and the row asserts the counts and `Launches` are cleared.

## Red-checks

- Row "a Go toolchain crash is no verdict and names the machine", with the clearing in `markToolchainCrash` removed:
  failed at `farmattempt_integration_linux_test.go:475` (record held a count; want no test count).
- Same row, with the `toolchainCrash(farm)` call site disabled: failed at `:472` (`noVerdict` empty, no `Host`).
- `TestToolchainCrash` new row: the old whole-log code returns `[signal SIGSEGV` for that log, which the fork traced by hand; not run against the old code.
  Not red-checked by a run.

Each break was restored, `git diff` showed only the intended changes, and the tier1 run was green before the commit.
The tier1 run reported `skipped 1` on `farm:septim` where the first run reported 0 skipped on the local host; the new row ran in both, so it is not the skipped one.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
