---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- **F1** (commit `e167d3c07`): `internal/machinecli/farmserver.go` reads the peer record in `stepPeerRecord` and resolves the units and state directory in `unitStartsOf`.
  `startOwnUserServer` and `startPeerService` apply their gate between the two.
  The review left unverified whether a test row can make `d.units` fail: it can, since the row loop can overwrite the field of the deps `newStartDeps` returns.
  Added the row `UnitsThatDoNotResolveFailNothingOnAMachineThatStartsNone` to `TestStart_StartsTheFarmServerOnlyWhileItServesAPeerAsThisUser`.
  Red-checked: with `unitStartsOf` moved back ahead of the gate in `startOwnUserServer`, the row ran and failed with `farm server outcome = "failed"; want ""`.
- **F2** (commit `19667093a`): `docs/gate-farm.md` states the accepted-hub condition for `lym machine start`.
  The sentence above it, on when the unit takes over, carried the same promise as F4 and got the same condition.
- **F4** (commit `19667093a`): the outside-unit message of `internal/peercli/start.go` promises the takeover at the next `lym machine start` only while this machine accepts a peer's hub.

## Self-check

- `fix-code-correctness`: no findings.
- `fix-code-consistency`: no findings.
- `fix-proposal`: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
