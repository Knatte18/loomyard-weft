---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The Blast radius line reads `gate` alone. The proposed trailing clause was not added, since the change description's validator takes no prose on that line."
  - id: F7
    disposition: fixed
---

# Fixer report, round 1

## Changes

- **F2** (`02bb43b88`, `3a63174d8`).
  `internal/farmserve/runner.go` adds `GOTMPDIR` to the final environment's unset list, beside the session bus variables.
  `internal/farmserve/doc.go` states the removal.
  `TestRunnerMode/ACommandGetsTheRunsEnvironmentOverTheSentOne` now sends `GOTMPDIR=/elsewhere`.
  `_lym/landing/summary.md` says a sent `GOTMPDIR` is removed.
  `gaterun.FinalEnv.Apply` drops every entry an `Unset` name matches, sent ones included, and `sessionBusEnv` is a `[]string`.
  Red check: with the unset list put back to `sessionBusEnv`, the row ran in tier 1 and failed with `the command's output holds GOTMPDIR; want none`.
- **F3** (`bba234bc6`).
  The cap comments in `internal/proc/memorycap_test.go` and `internal/testcover/runner_test.go` no longer quote the measured figure.
  Comments only.
- **F4** (no commit, the file is under `_lym`).
  The Blast radius line of `_lym/landing/summary.md` is `gate`.
  `lym loom validate-description` passed after the last edit.
- **F7** (`9b0034ca9`).
  `internal/gaterun/child.go` logs a warning when the cancel before the tied handle exists kills no process group.
  That covers an unread start time, which makes `proc.KillTree` report false with no error.
  The change is a log line, and no test was added or changed.

## Verification

- Tier 1 on `internal/farmserve`, `internal/gaterun`, `internal/proc` and `internal/testcover`, run before the F2, F3 and F7 commits: 453 passed, 0 failed, 14 skipped.
- Tier 0 on the same packages before those commits: 334 passed, 0 failed, 43 skipped.
- Tier 0 on `internal/farmserve` after the self-check edit to `doc.go`: 157 passed, 0 failed, 25 skipped.

## Self-check

- fix-code-correctness, LOW, `doc.go` sentence added for F2 has an unclear "It": fixed (`3a63174d8`).
- fix-consistency, LOW, the same sentence: fixed, merged with the above.
- fix-proposal, LOW, the same sentence: fixed, merged with the above.
- fix-affected-set: no findings; its note outside its lens names the same sentence, fixed with the above.

## Disputed

## Deferred

## Rulings
