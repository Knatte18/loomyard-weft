---
dispositions:
  - id: F1
    disposition: fixed
---

# Fixer report, round 1

## Changes

- **F1.** The premise held: `internal/testkit/farmkit/apt.go` and `internal/farmserve/apt_integration_linux_test.go` each declared the apt-get recordings directory.
  - `farmkit` exports `AptRecordingsDir(t testing.TB) string`, and `AptStandIn` calls it.
  - `farmserve`'s `aptRecordingsDir` is deleted, and `recordedAnswer` reads through `farmkit.AptRecordingsDir`.
  - Beyond the proposal, a third declaration of the same directory, `aptRecordings` in `internal/farmserve/provision_test.go`, is deleted too, and `TestAptReaders` reads through the same helper.
- **Self-check follow-up.** The `apt.go` file header and the `farmkit` package doc name the recordings directory the kit hands out.

No test was added and no assertion changed, so no red-check applies.

## Verification

- `lym gate test --tier 0 --tier 1 ./internal/farmserve ./internal/testkit/farmkit` on the F1 code: tier1, which covers tier0, 254 passed, 0 failed, 0 skipped.
- `lym gate test --tier 2 ./internal/gatecli -- -run '^TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests$' -count=1`: the farm skipped the test for want of `newuidmap`; the gate's rerun on this machine ran it and it passed.
- After the doc-only commit: `lym loom lint-comments` clean, and `lym gate test --tier 0 ./internal/farmserve` 168 passed, 0 failed, 25 skipped.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: the `apt.go` header and the `farmkit` package doc spoke only of the stand-in — fixed.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
