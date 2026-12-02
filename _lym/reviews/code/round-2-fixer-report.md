---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1 (commit `1be48eb64`): `AddTemplateExcludePaths` in `internal/fabricengine/reinterpret.go` starts `held` empty when the list node's short tag is `!!null`, so `warp_exclude: ~` no longer keeps `~` as a path.
  The `OwnListIsTilde` row in `internal/fabricengine/reinterpret_test.go` pins the `~` form with the same output as `OwnListIsNull`.
  The `Tag` and `Style` lines are kept.
- Red-check: with the guard replaced by `if true`, `TestAddTemplateExcludePaths/OwnListIsTilde` failed under `lym gate test --tier 0 ./internal/fabricengine -- -run TestAddTemplateExcludePaths`.
  The other rows passed.
  The guard was restored and `git diff` was empty.
- Gate: the same call passes with the fix in place.

## Self-check

Four forks returned a report, and each reported no findings:

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None. F2 is `decision`-class and held by the parent, so this report leaves it out.

## Rulings

None reached this round.
