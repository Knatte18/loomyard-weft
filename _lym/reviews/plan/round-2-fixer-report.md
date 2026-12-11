---
dispositions:
  - id: F16
    disposition: fixed
---

## Changes

F16, fixed as proposed:

- `02-squash-fold-rule.md`:
  - `BoltSquashFacts` drops the owed-push, pull and closing-pull read flags and errors and gains the board path.
  - `BoltSquashRule` lists `ActionBoltSquashOwedPush` first, then `fabriccore.ActionBoardPull`, and a second `ActionBoardPull` for the closing pull once the push outcome is in the snapshot; it reads their results from `snapshot.Outcomes`.
  - Added `ActionBoltSquashOwedPush` under Create, `ActionBoardPull` under Uses, and a tier0 row `AClosingPullIsListedOnlyAfterTheLandedPush`.
  - The owed push and both pulls carry `Path` set to the board path.
- `05-bolt-squash-verb.md`:
  - Added `runBoltSquashOwedPush` under Create, `ActionBoardPull` and `runBoardPull` under Uses, and the three action kinds under Uses.
  - Steps 2 and 7 and the paragraph on state-changing verbs are rewritten, and `boltSquashRead` holds only pure reads with no memo.
  - `Squash` sets `env.sync = opts`, and the registry gains three runners.
  - The `afterPull` hook now runs at the start of the tips field's reader, since the shared `runBoardPull` holds no hook.
- `00-overview.md`: the line on the engine's action kinds names the three new kinds and the existing board pull.

Not checked: the Intent rewrites were not run through `lym loom validate-plan --overlay`.
No test was added or changed in code, so no red-check applies.

## Self-check

All four forks returned a report, saved beside this file as `round-2-fixer-report.lens-<lens>.md`.

- fix-consistency, MEDIUM, `00-overview.md` stale "two new action kinds": fixed.
- fix-consistency, MEDIUM, `afterPull` hook with no owner (also fix-claims MEDIUM, fix-proposal MEDIUM): fixed, the hook runs in the tips reader.
- fix-consistency, MEDIUM, owed push without `Path` (also fix-claims MEDIUM, fix-proposal LOW, fix-affected-set LOW): fixed in both cards.
- fix-consistency, LOW, card 5 Uses omits the new action kinds: fixed.
- fix-claims, LOW, `runRule` use of `env.sync` unconfirmed: checked, `pull.go:195` sets `env.sync` as the plan says.
- fix-proposal, LOW, a runner error might abort `runRule`: checked, `internal/fabricengine/executor.go:153-160` records the error as an outcome class and the rule still runs, so the closing-pull row is reachable; no change.

## Disputed

None.

## Deferred

None.

## Rulings

None.
