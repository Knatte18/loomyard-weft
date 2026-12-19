---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The new catch-up row calls c.wire instead of gateNetworkCalls and wireCatchUpSeams, so it also fails when wire drops the gate call. The verdict fetch in armAt still has no test."
  - id: F4
    disposition: fixed
---

## Changes

Commits: `e58591b5c` (F2 and F3, which share `passgate_integration_test.go`) and `45d1b5b9d` (the self-check's fixes).

- **F2**, choice (a): `fabricengine.HandOverRequest` has a `Context` field, `OriginBattenStatus` takes a context,
  and `pairteardown.HandOver` and `HandOverOwnedElsewhere` pass `RunPush.Context` to both.
  The facts the finding left unverified: `handOverRead.reader()` builds a `newSnapshotReader` with no network context,
  and `HandOverTips` took no admission. The self-check added one, before the teardown lock.
- **F3** (fixed differently): a `TestPassNetworkGate` row runs `c.wire` and then `c.catchUp()` on a cancelled pass.
  The fact the finding left unverified: with the seam's context replaced, the whole catch-up returned nil on the copied hub,
  so the machine registration succeeds there.
  `hubRunVerdict(c.networkContext, ...)` in `armAt` is covered by no test.
- **F4**: the change description's `## To check by hand` names `TestTierPurity_UntaggedTestsSpawnNothing`.
  `.lym/verify/verify-3.log` line 17 reports it as not run by that call.

Red checks, each through `lym gate test --tier 1`:

- `TestPassNetworkGate`, catch-up row: with `context.Background()` in `wireCatchUpSeams`, `the call = <nil>`.
- `TestPassNetworkGate`, cancelled hand-over row: with `context.Background()` at `HandOver`'s origin read,
  the call returned `ErrHandedOver` instead of `context.Canceled`.
- `TestPassNetworkGate`, in-flight hand-over row: without `Context: push.Context` in the `HandOverRequest`,
  the slugs in flight were `[]`.
- `TestMerge_LandsAPairOnItsParentAndHandsTheTipsOver`: with the request's context ignored in `runHandOver`,
  `HandOverTips() waited at no gate`.

No test fails when `reader.network = ctx` alone is removed from `runHandOver`, now that the admission waits first,
and none checks that the admission comes before the teardown lock.

## Self-check

- fix-code-consistency, LOW, `HubCatchUp` doc leaves out the hand-over: fixed.
- fix-code-consistency, LOW, `## To check by hand` leaves out the new tests: fixed.
- fix-code-consistency, LOW, no test pins `Context: push.Context` in `HandOver`: fixed, with the in-flight row.
- fix-code-consistency, LOW, the verdict fetch has no test: fixed, stated under F3 above.
- fix-code-correctness, MEDIUM, the design decision is false for the hand-over: fixed, by the admission and the reworded decision.
- fix-code-correctness, LOW, no test pins `Context: push.Context` in `HandOver`: fixed, same change as above.
- fix-proposal, MEDIUM, a pause could hold a hand-over while it holds the teardown lock: fixed,
  `runHandOver` is admitted at the request's gate before it takes the lock.

## Disputed

## Deferred

## Handed to the parent

## Rulings
