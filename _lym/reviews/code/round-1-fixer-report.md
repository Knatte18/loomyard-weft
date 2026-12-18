---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "Setting the farm skips on the build-failure result does nothing, since a failed or refused build returns from report before the result's tally is read; the tally is set on the returned run end instead, and the same is done for the refusal exits and the peer rerun's exits."
  - id: F3
    disposition: fixed-differently
    reason: "Cutting both test names at the first / would count a skipped sibling subtest as the farm-skipped one, so a farm-skipped test matches a local skip of the same name or of a test it is a subtest of."
  - id: F4
    disposition: fixed
---

## Changes

Commits `a8068186d` and `3c00bf0b4`.

- F1: `failOnUnmovedToolSkips` fails a passing peer rerun whose skipped tests cannot be selected, outside upkeep.
  `farmRig` keeps no row off, so `fallbackCase` got a `keptOff` field and a new row.
  Red-checked: with the call disabled, the new row failed on the missing line, exit code 0 and record outcome.
  The `**Design decisions**` bullet of `_lym/landing/summary.md` names the case; `lym loom validate-description` passes.
  `docs/gate-farm.md`, `farmdoc.go` and the `runFarm` doc comment state the behaviour.
- F2 (fixed differently): the farm's skip count now survives the slot-acquire halt, a failed or refused build,
  a refused local attempt, and the peer rerun's halts, refusal, no-verdict and cancelled exits.
  Red-checked for the failed build: with that assignment removed, the row "a rerun of a shared-build tier whose local build fails runs no command" failed with `{skipped:0 unrun:0}`.
  The other exits have no test and are not red-checked.
- F3 (fixed differently): `tierResult.farmSkips` and `farmSkipsRanHere` replace the count, and `farmSkipTally` counts only farm-skipped tests that also skipped here.
  No fixture gives a local skip outside the farm's set, so no row was added and the matching is not red-checked.
  The record counts in `runSkippedHere` are unchanged.
- F4: `docs/gate-farm.md` describes the closing line.
- From the self-check: the closing line's way forward reads "take the step the lines above name", since a halt prints no skip line.

Gate on the final tree's content: `lym gate test --guards ./internal/gatecli` and `lym gate test --tier 1 ./internal/gatecli` passed.
The tier 1 run skipped `TestNextestJUnitContract` here, since `cargo` is not on PATH.

## Self-check

- fix-code-correctness, LOW, peer rerun's no-verdict and refusal exits lose the first attempt's skips: fixed.
- fix-code-consistency, BLOCKING, the failed-build exit still drops the farm's skips: fixed.
- fix-code-consistency, MEDIUM, refusal exits drop the count: fixed.
- fix-code-consistency, MEDIUM, peer rerun's own end loses the first attempt's skips: fixed, merged with the correctness finding.
- fix-code-consistency, LOW, package doc not updated: fixed.
- fix-proposal, LOW, closing line points at skip lines never printed: fixed.
- fix-proposal, LOW, peer rerun loses the first attempt's count: fixed, merged with the correctness finding.
- fix-proposal, LOW, a local run that started no test counts the farm's skips as run: fixed differently.
  Only the `farmSkipTally` doc comment changed, to state what the code counts.
  The behaviour predates this round's fix, and the result holds no names of the tests that started.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
