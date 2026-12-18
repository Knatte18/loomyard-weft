---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

- **F1** (`lymnet/farmserve/scheduler.go`, commit a61e7256f): `leaseSlots` returns `max(slots, 1)`.
  New row `AnEmptyPoolGrantsNoQueuedRequestUntilItGrowsAgain` in `TestScheduler`.
  Red-check: with the `max` removed it failed with `granted runs = [1 2]; want [1]`; restored, gate green.
- **F2** (same commit): `report` clamps `slots = max(slots, 0)`.
  New row `APeersReportNeverCountsLessThanNoFreeSlot` in `TestScheduler`.
  Red-check: with the clamp removed it failed with `report(a).Slots = -1; want 0`; restored, gate green.
- **F3** (`internal/gatecli/farm.go`, commits 8eddbc8fc and 7ab7f4078): `farmStatusOf` reports each farm's slots from `farmPool`, the last queue report's `Pool` when above 0 and else the Hello's `Slots`.
  This covers every farm in `farms[]`, walking `record.Farms` and each `record.Others` link's farms with that link's queue.
  A self-check fork found the top-level `slots` field still read `farm.Slots`; it now uses `farmPool` too.
- **F4**, **F5** (`_lym/landing/summary.md`, not committed since it is a run record): the Tests section lists the raised-cap case, and the blast radius reads `hub`.
  `lym loom validate-description` answered ok.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM: F3 left the top-level `slots` of `farmStatusOf` on `farm.Slots`; fixed as proposed in commit 7ab7f4078.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
