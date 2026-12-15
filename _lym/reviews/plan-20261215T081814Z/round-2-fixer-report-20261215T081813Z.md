---
dispositions:
  - id: F9
    disposition: fixed
---

## Changes

F9, fixed as proposed, in `_lym/plan/06-retire-board-server.md`:

- Removed the `**Move:**` group.
- Added `internal/boardserve/owneronly_windows_test.go` to `**Delete:**`, after `internal/boardserve/write.go`.
- Added a `**Create:**` group holding `internal/hubview/owneronly_windows_test.go`.
- Added an Intent line under The removal naming that file as `tier0`, since its one test, `TestHardenFileGrantsOnlyTheOwner`, opens with `tiergate.Require(t, 0)`.
- Kept the `git mv` prose and every other group as written.

No test was added or changed, so no red-check applies.

## Self-check

- fix-consistency: no findings.
- fix-claims: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

Gate finding `create-already-exists/6-retire-board-server[blocking]`: the Create target `internal/hubview/owneronly_windows_test.go` already resolves, because the landed commits hold that file.
Deferred by name, as the review's F9 `fix` directs: the arbiter's amendment ("Card 6 (06-retire-board-server) names the moved test as a Delete and a Create") is the ruling, and the check reads a tree the move already changed.
No other shape of the amendment's Create is admitted, so no plan edit closes it; the parent closes it by accepting the amendment over this check.
Every other gate finding is informational (`delete-target-gone`, `create-new-unit`) and needs no change.

## Rulings

None.
