---
dispositions:
  - id: F28
    disposition: fixed
  - id: F29
    disposition: fixed
  - id: F30
    disposition: fixed
---

## Changes

- F28 (`beb457e72`), `internal/kwinplace/contract_test.go`: the read-only contract test now compares the field names of the real query report with the recorded one, per line kind.
  It also asserts that every real and recorded kscreen output holds `name`, `enabled` and `priority`.
  The comparison looks into every nested object, so it covers the `tiles` objects the fix named and the rectangles too.
  One addition beyond the proposal: the filled-window check requires a non-empty `Output`,
  because `query.js` reports `""` when it reads no output and a comparison of names cannot see that.
  The test needs a live desktop, so it was compiled and not run.
- F29 (`4254ace2d`), `internal/kwinplace/runner_test.go`: `stateErr` became `hangState`,
  so the load state read fails on the runner's own per-call timeout, asserted as `context.DeadlineExceeded`.
- F30 (`1e7454c57`), `internal/reedcli/window_test.go`: `os.Getwd` became `lymcwd.Getwd`, and the `os` import is gone.

`lym gate test --tier 0` over `kwinplace`, `reedcli` and `lymcwd` reported no failures before the commits.

## Self-check

No fork returned a finding.

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

Two forks noted things outside the change set, which this round leaves as they are:

- `TestContract_TheRealKWinAppliesAsRecorded` compares line kinds and not field names.
- `internal/kwinplace/flow_test.go` writes errors by hand into its seams.

## Disputed

## Deferred

## Rulings
