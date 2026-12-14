---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed direct-call check still misses TestPRReview_Call, which reaches newPRSessionWorld through newPRReviewFixture and prReviewTestDeps in prreview_test.go, a file that imports no kit. The scan now follows plain helper calls transitively, and seeds them from helpers whose body names a kit's package instead of from every function of a kit-importing file."
  - id: F3
    disposition: fixed-differently
    reason: "Two parts of the proposal were not made. Held names are read from each run's held list instead of request.held, since planTierRuns applies no skip for a tier whose command holds no {args} or under a caller's filter flag, so such a test does run. A whole run's target is the wildcard ./..., which the proposed path.Join comparison matches to no package, so wildcards are matched as trees."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- **F1** (`8296168ef`): `missingCapabilitySkip` matches `tenter does not enforce here`, with the same case in `farmdoc.go`, `docs/gate-farm.md`, `TestCounters` and the change description.
- **F2** (`5ff0a28fe`): `recordingTests` counts a test whose file imports a kit, or that calls a helper of its directory's test files that reaches one.
  `importsRecordingKit` is replaced by `recordingKitNames`.
  `stepsdoc.go`, `TestRecordingTests` and the change description follow.
- **F3, F4** (`5ff0a28fe`): `unrunEditedTestLines` takes the plan and decides per test through `callRunsTest`: a listed run of the tier or a covering tier that holds the package and does not hold the test back, or the guard step listing it.
  F3's unverified fact holds: `scopeInvocations` passes each module's module-relative targets to its invocation.
- **F5** (`5ff0a28fe`): a command that takes targets and no `{args}` gets `--tier <n> <package>`.
- **F6** (`31e251db7`): the `vetStep` field comment names both kinds of vet run.
- Self-check fixes: `255cae2e5` and `339f0df8b`.

`lym gate test --guards ./internal/gatecli` passed after each group of changes, and `lym loom validate-description` reports ok.

### Red checks

All at tier0; every break was restored and the tree checked clean.

- `TestCounters`: the `TestJ` row, run before the matcher changed, failed on the missing tool skip.
- `TestRecordingTests`: with the transitive loop disabled, `TestCallsThroughAnotherHelper` was missing.
- `TestUnrunEditedTestLines`, F3 to F5 rows:
  with `invocationHolds` broken, the rows for a package the run does not hold and for the covering wildcard failed;
  with the held check removed, the held row failed;
  with the guard branch disabled, the guard row failed;
  with the no-`{args}` fallback reverted, the tier4 line in the first row failed.
- `TestUnrunEditedTestLines`, self-check rows:
  without the nested-module condition, the covering wildcard row failed;
  with a listed guard test counted without a guard run, the unreached-guard row failed.

## Self-check

- fix-proposal: no findings.
- fix-code-correctness, LOW: under `--stop-on-fail` a guard test whose run was never reached went unnamed. Fixed: `run.go` passes the reached runs, and a guard listing counts only with its guard run among them.
- fix-code-correctness, LOW: a `./...` run was taken to hold a nested module's packages. Fixed.
- fix-code-consistency, LOW: a replay reached through another package's helper (`envkit`) is not found, while `stepsdoc.go` claimed every stale recording fails. Fixed by stating the bound there; the scan stays within a package's own test files. Which tests reach `envkit`'s replay was not checked.
- fix-code-consistency, LOW: the `planTierRuns` doc comment named no importer vet run. Fixed.

The consistency fork also noted, outside its findings, that other tenter-related skips, such as the one at `internal/testkit/lymbin/tenter_linux.go:84`, are not matched by `missingCapabilitySkip`.
I did not check or change them.

## Disputed

## Deferred

## Rulings
