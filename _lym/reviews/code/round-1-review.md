---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/gatecli/farmattempt_test.go#TestRunFarmAttemptJudgesOnTheCallersSide
    summary: No test catches a break in the new carried-toolchain wiring; TestFailOnCarriedToolSkips feeds farmExtraToolchains by hand, so a dropped copy in runFarmAttempt or the runner silently turns the carried-program check off for every extra toolchain
    fix: "Add a row to TestRunFarmAttemptJudgesOnTheCallersSide in internal/gatecli/farmattempt_test.go whose endedLease result is farmwire.RunResult{Started: true, ExtraToolchains: []farmwire.Toolchain{{Language: \"typescript\", Version: \"v22.12.0\"}}} and whose check asserts got.farmExtraToolchains equals that literal list (reflect.DeepEqual or slices.Equal on the one element). This pins the copy at internal/gatecli/farmattempt.go:755 at tier 0. For the runner's copy at internal/farmserve/runner.go:232, add an assertion on the returned RunResult.ExtraToolchains to the existing runner integration test that runs a request with an extra toolchain, if one exists; unverified: I did not find which test in internal/farmserve/runner_integration_linux_test.go runs runRequest with ExtraToolchains set, and if none does, leave the runner side to the tier-0 row above. Unverified too: that the new row fails once the line at farmattempt.go:755 is removed."
---

The diff carries the farm run's extra toolchains back on `farmwire.RunResult.ExtraToolchains`, from `runRequest` through the listener's relay (decoded and re-encoded as the same type) into `tierResult.farmExtraToolchains`, and `farmPrograms` now counts only those beside the hub language's own.
Both Goal cases close: a configured language the listener did not provision is absent from the result, so its skip stands;
a provisioned one counts whatever lock the worktree holds.
A provisioned toolchain whose binary is gone is refused by `findToolchain` before any test runs, so the skip path is reached only when the binary is present but a program of the language's farm block (such as `npm` beside `node`) is not;
the new way-forward wording, an incomplete toolchain distribution on the farm, matches that case.
The protocol bump is read symbolically everywhere, and the field tag list in `pairing_test.go` carries the new tag.

### [MEDIUM] The new carried-toolchain wiring has no test

**Location:** `internal/gatecli/farmattempt_test.go#TestRunFarmAttemptJudgesOnTheCallersSide`

**Issue:** `TestFailOnCarriedToolSkips` sets `tierResult.farmExtraToolchains` directly, so no test runs the copy in `runFarmAttempt` (`internal/gatecli/farmattempt.go:755`) or the runner's fill (`internal/farmserve/runner.go:232`).
A break in either leaves the field nil, and every farm pass whose test skipped for a program of an extra toolchain the run had then stands with that test unrun, which lands code no test ran.
`TestRunFarmAttemptJudgesOnTheCallersSide` already drives `runFarmAttempt` at tier 0 with a stub lease returning a `RunResult`, so one row there covers the gatecli hop cheaply.

## Rejected

- Merge danger `two-way` on a wire-format change: `RunResult` is a protocol message, not a stored record, and the protocol handshake refuses a peer of another version, so a revert moves both ends back with the farm's next update as the change description says.
- Commit message claim that a provisioned toolchain whose program goes missing fails the pass: holds for a program of the farm block other than the binary `findToolchain` checks; a missing binary is refused before the run, which the change description states.
- A tier env that sets PATH replaces the runner's PATH, so the result could name extras the commands lacked: predates the diff and the diff does not change it.
- The budget re-run's result skips `failOnCarriedToolSkips`: unchanged by the diff, which applied the check to the first attempt alone before and after.
