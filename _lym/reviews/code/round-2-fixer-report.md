---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1: added one bullet under `## What changes` in `_lym/landing/summary.md`.
  It names the step loop's wait for a lym end's signal (`recordTerminatingSignals`, `signalDeliveryBound`, 4 seconds) and why this branch needs it.
  The finding marked the reason unverified.
  I read it in `_lym/kept/gatefix/Darn-Write-7-0/verify/`:
  the branch's verify run failed on the lym-end case of `TestLoopIntegration_ChildTreeDiesWithLoop`, and commit `7e3756835` fixed it.
  The race is older than this branch, and the bullet says so.
  `lym loom validate-description` answers ok.

No code or test changed, so there is no commit, gate run or red-check.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Rulings
