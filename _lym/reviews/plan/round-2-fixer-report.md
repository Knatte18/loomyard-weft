---
dispositions:
  - id: F21
    disposition: fixed
---

## Changes

- F21, `_lym/plan/05-boardengine-push-replay-flow.md`: the Bolt pulls under a replaced board replayer now run as one serial subtest outside the parallel group.
  It captures the log on its own `t`, runs its three steps serially over one hub in their `runInOrder` order,
  and carries a comment naming the replayer registry and logger.
  The capture's scope is stated so that the logger is restored before the parallel rows run.

## Self-check

- fix-consistency: no findings.
- fix-claims: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
