---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "placeRun reads e.farmThrottle() again at the grant for every placement. The proposed type assertion on throttledLease was not made: a throttle that ends while the run holds the slot and waits in the farm queue would still run at -p=2 and record throttled_until, which the finding names as a defect."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "throttleOf passes over an unreadable record and returns its error instead of calling logger.Warn itself. The placement wait reads the throttle once each second, so the proposed warning repeated for the whole wait; farmThrottle now warns once per call and FarmBarLine logs at Debug."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

## Changes

- F1: `writeFarmMachineSetup` drops the hub from every other farm machine's record and rewrites that machine's setup script, through the new `updateFarmMachine`.
  `gate.farm.ssh` holds one destination, so a hub pairs with one farm machine at a time.
  `docs/gate-farm.md` says so.
  The `pair` help does not: the sentence took it past the command help's length cap, which the verify gate reported
  through `TestCLIForm_EveryCommand`, so it was removed again.
  That test and `lym gate test --guards ./internal/gatecli` pass after the removal.
- F2: `placeTier` reads the throttle before each weighing.
  A throttle that starts during a farm wait ends the wait and starts it again, so the run takes this machine's slot first.
  `placeRun` reads the throttle again at the grant.
  On the review's unverified point: under a throttle the runs reach the farm in slot-lock order, so the restart keeps the one-at-a-time rule that applying `-p=2` at the grant alone would break.
  I did not read how the farm queue orders a re-sent request.
- F4: the package doc names `farm-throttled` in the summary line.
- F5: no code change; the `Pattern-Departure: PATTERN-cli-cobra` trailer is on the F1, F5, F6, F7 commit.
- F6: `status` lists an unreadable record with an `error` field that names `throttle off <machine>`.
- F7: a successful `on` or `off` asks every hub in the machine's record to refresh its bar.
- F8: a failed `cd` ends the farm click line.
- F9: `throttled_until` is traced for every throttled placement.

Tests checked red:

- `TestWriteFarmMachineSetup`: with the drop from other machines skipped, the hub was listed under both machines.
- `TestPlaceTier_AThrottleSetDuringAFarmWaitAsksAgainUnderIt`: with the restart disabled, the wait ran to its context's end after one request.
- `TestHubThrottle_FollowsTheRecordOfTheHubsFarmMachine`: with `throttleOf` stopping at the unreadable record, neve's throttle was lost.
  Checked again after the self-check changed the assertion.
- `TestComposeSwitchCommand/farm_click/posix`: with the bare `cd` restored, the line differed.

No test covers the read at the grant in `placeRun`, the bar refresh (F7) or the trace field (F9).

## Self-check

- fix-code-correctness, LOW: a throttle starting during a farm wait did not restart it while the local pool was unreadable — fixed.
- fix-code-consistency, LOW: the `FarmBarLine` doc said Debug while `throttleOf` logged at Warn — fixed.
- fix-code-consistency, LOW: `reedengine`'s docs did not name a throttle change as a writer of the bar signal — fixed.
- fix-proposal, LOW: an unreadable throttle record warned once each second during a wait — fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
