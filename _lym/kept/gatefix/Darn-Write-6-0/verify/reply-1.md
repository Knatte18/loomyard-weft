# Gate fix reply

## Fixed

`internal/gatecli` `TestFarmFlowsOnOneLiveFarm/CancelsAStalledClientAndCarriesAPass`, in commit `f4973b1a7`.

The test helper `startLeaseRun` never released its lease, and a run that ends with a result keeps its farm slot held.
The subtest's `beside` run therefore stayed a holder, and `awaitIdleFarm` timed out.
The helper now releases the lease once the run ends; no assertion changed.

The branch did not cause this failure: earlier gate logs under `_bolt/.lym/gate/runs/` show the same subtest failing.

## Left

Nothing.

## Checks

`lym gate test --gate darn-write` passed (tier1, 0 failed), and `lym loom lint-comments` reported nothing.
