---
dispositions:
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

# Fixer report, plan review round 2

## Changes

All in `_lym/plan/07-viewcli-verbs.md`.

- F12: the `serve` paragraph calls `proc.ReapInheritedChildren` before `hubview.Run` and logs a failure without stopping.
  `**Uses:**` gains `internal/proc#ReapInheritedChildren`.
- F13: the `serve` paragraph states a production `LockWait` of 5 seconds.
  `TestViewServe_HoldsOneServerAndEndsIdle` starts the first server with `--idle-bound 10s`,
  sends it an authorized request every second until the second serve is refused,
  then waits up to a minute for it to end.
- From the self-check: `serve` gains a hidden `--lock-wait` flag, `serveOptions` takes `lockWait`,
  and the test's second serve passes `--lock-wait 100ms`, so no test waits out the production `LockWait`.
- From the self-check: the reap sentence says "before `serve` starts a child of its own",
  since root's pre-run runs ahead of `serve` and can start git.

No test code changed, so nothing was red-checked.

## Self-check

- fix-consistency: no findings.
- fix-proposal, MEDIUM, the test waits out the production `LockWait`: fixed as proposed, by `--lock-wait`.
- fix-claims, LOW, "before anything starts a child" overstates: fixed as proposed.
- fix-affected-set, MEDIUM, the test waits out the production `LockWait`: fixed, merged with the fix-proposal finding.

## Disputed

None.

## Deferred

None.

## Rulings

None.
