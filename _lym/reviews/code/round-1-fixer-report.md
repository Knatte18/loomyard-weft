---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## Changes

- F1: `TestGateRedFirst_Dotnet` now also reads `gateslot.FindRunnerCrash` over the verb's output, so a test run that crashes in its run and its rerun fails as a crash.
  Red check: with `judgeDotnetRedFirst`'s `exitCode == 0` widened to `exitCode >= 0`, both rows ran under tier1 and failed; restored, they passed.
  The `runnerCrashed` branch itself is not red-checked, since no run can force a real CLR crash.
  The review's unverified fact holds: the tier runs write to the verb's stderr (`internal/gatecli/redfirstdotnet.go`), which the test captures in `out`.
- F3: `_lym/landing/summary.md` now says the crash was seen once, did not repeat, and its cause was not established.
  Its bullet on the integration test also covers a crashed test run, as F1 changed it. `lym loom validate-description` passes.
- F4: the `shared_build` description in `internal/gateslot/template.yaml` says the build runs once more after a crash signal.
- F5: the `rerunDelay` and `defaultRerunDelay` comments in `internal/gatecli/cli.go` name the shared build's rerun.
- F6: the `buildDone` comment in `internal/gatecli/run.go` says when it is cleared again.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, the rewritten summary line ran past the line limit: fixed.
- fix-proposal: no findings.
- fix-affected-set: LOW, the `defaultRerunDelay` comment still named a tier's rerun alone: fixed.

## Gate results

The last `lym gate test --gate code-burler-fix` run exited 1 on a budget finding alone, with no failing test (2061 passed, 3 skipped; the guard run passed).
`internal/gatecli` took 115.1s, and 166.2s in its re-run, against its exempt budget of 110s.
Its slowest tests are the live farm flows, which this round did not change.
This is left unfixed: closing it means cutting that package's tests, which no finding covers.

An earlier run of the same gate failed one test, `TestGateTest_DetachedRun_FrontLifeCycle`, on a timeout.
It passed when run alone and did not fail in the last run.

## Disputed

None.

## Deferred

None.

## Rulings

None.
