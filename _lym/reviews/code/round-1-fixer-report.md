---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Round 1 fixer report

## Changes

- F1 (commit `9d2f05ecc`): `TestVerify_ReadsTheRunnerCrashAndTimeoutLines` returns on its first failed row,
  and its doc comment says so.
  No assertion was added, changed or moved, so no red check applies.
- F2 (`_lym/landing/summary.md`, no commit): the wall-time sentence now compares no times.
  The fact F2 names as unverified, the 5.1 s figure, does appear in `lym gate report --slug test-fold-verifytree`:
  a tier 2 `tier_runs` entry on `septim` has `wall_seconds` 5.14.
  The finding's premise holds all the same, since the summary gave no before figure.

Verification: `lym gate test --guards ./internal/verifytree` passed,
and `lym gate test --tier 1 ./internal/verifytree` ran 63 tests with none failed or skipped.
`lym loom lint-comments` and `lym loom validate-description` reported nothing.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the summary's crash-table bullet did not say that a failed row ends the test: fixed
  (`_lym/landing/summary.md`, no commit).
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
