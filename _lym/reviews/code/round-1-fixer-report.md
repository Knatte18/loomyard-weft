---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1, commit `0ad5a6df2`: `farmLackingWarning` in `internal/gatecli/farmlacking.go` takes the hub's current farm SSH destination and returns "" when `notice.SSH` differs from it.
  `internal/gatecli/run.go` passes `cfg.Farm.SSH`.
  The two calls in `internal/gatecli/pair_integration_linux_test.go` pass `destination`, which the test asserts equals `cfg.Farm.SSH`.
  `TestFarmLackingWarning` in `internal/gatecli/farm_test.go` gained the row `ANoticeOfAFarmMachineTheHubNoLongerUsesWarnsOfNothing`.
- Red-check: with the `notice.SSH != currentSSH` comparison removed, `TestFarmLackingWarning/ANoticeOfAFarmMachineTheHubNoLongerUsesWarnsOfNothing` ran and failed, because the warning line was returned where "" was wanted.
  The comparison was then restored, and `git diff` showed only the intended changes.
- `lym gate test --guards ./internal/gatecli` passed before the commit, and `lym loom lint-comments` passed.
- Gate repair: the comment gate refused the `farmLackingWarning` doc comment, whose first sentence wrapped across two lines.
  A follow-up commit rewrote it as one sentence per line.
  `lym loom lint-comments --base 267787011765b072536911c0b72bdc9b83747d22` and `lym gate test --guards ./internal/gatecli` passed afterwards.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
