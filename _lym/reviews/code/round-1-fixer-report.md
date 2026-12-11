---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- **F1** (fixed as proposed, commit `6a91f0dd9`): added the row "the extra toolchains the farm run had are kept for the carried-program check" to `TestRunFarmAttemptJudgesOnTheCallersSide` in `internal/gatecli/farmattempt_test.go`.
  Its lease returns `farmwire.RunResult{Started: true, ExtraToolchains: [{typescript v22.12.0}]}`, and it asserts with `slices.Equal` that `got.farmExtraToolchains` equals that list.
  The review's unverified fact about the runner side: no test in `internal/farmserve/runner_integration_linux_test.go` sends a request with `ExtraToolchains` set (the only farmserve test that sets it is `provision_test.go:79`, a provisioning test), so per the `fix` key the runner side is left to the tier-0 row.
  - Red-check: with `farm.farmExtraToolchains = result.ExtraToolchains` removed from `internal/gatecli/farmattempt.go`, the row ran at tier 0 and failed with `farmExtraToolchains = []; want [{typescript v22.12.0}]`.
    The line was restored and `git status` showed a clean tree.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW (the new row never runs the runner's fill at `internal/farmserve/runner.go:232` or the listener relay): deferred.
  The premise holds, and the review's `fix` accepted it.
  Closing it needs a runner-mode test that sends `ExtraToolchains`, and `runRequest` refuses any extra toolchain `findToolchain` cannot find,
  so the test needs a second language's toolchain on the test host, which no runner integration test assumes today.
  Whether to require that on the tier-1 host is the parent's call.

## Disputed

None.

## Deferred

None of the review's findings.
The self-check's runner-side gap is deferred above: it closes with a decision to require a second language's toolchain on the tier-1 test host, and then a `TestRunnerMode` row asserting `result.ExtraToolchains`.

## Rulings

None.
