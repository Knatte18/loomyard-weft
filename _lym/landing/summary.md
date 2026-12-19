# Keep farm-first runs on the farm through listener restarts

Under `beam.gate_host: farm-first`, `lym gate test` used to send a tier run back to this machine whenever the farm was briefly out of reach, even though the farm machine was about to take runs again.
This happened when the listener drained after a lym binary replace, when no listener was running yet, during a first dial or redial, and when a farm was connected but still on another build or taking a deployed update.
Tier0 was also left out of farm-first and weighed as under `auto`, and a run the weighing kept on this machine recorded no cause.

## What changes

- **Bounded wait for an expected peer.**
  `farmcore.DecideRoute` takes two new facts, `FarmFirst` and `Waited`.
  A farm-first run that also has this machine as a candidate now waits for a peer the way a run with no local candidate does, for up to `farmcore.FarmFirstWait` (two minutes).
  A peer counts as expected when its listener is draining or not running, when a first dial or redial is due, or when its refusal is younger than the redial grace.
  After that window the run runs here and names each peer's cause.
  `awaitPeers` measures the wait.
  `startPendingListener` now also starts the listener again for a farm-first run once the drain has ended.
- **First dials count under farm-first.**
  A farm-first call now asks for the farm, so a listener that has just started, or an SSH start of the farm server, reads as a dial that is expected soon.
- **Build mismatch and deploy.**
  `listenerLeaser.Farm` now reads a connected farm that takes no run of this hub as a `*farmRefusal` dated from its connection.
  This covers a farm whose `BuildDown` or `Down` cause is set, such as one running another build or taking an update.
  Before this change such a farm read as up, and the lease request then failed.
  Because the farm dials again on the new build, the refusal is brief, and a farm-first run waits it out.
  A farm stopped only by its release cause (`ReleaseDown`) still reads as up.
- **Lease withdrawn by a draining listener.**
  When a farm-first run's farm attempt ran nothing and its peer now reads as pending, `placeRun` places the run once more, so it waits for the new listener.
  Without that condition it falls back to this machine as before.
- **Tier0 under farm-first** now goes to the first peer with free slots, as the other tiers do.
- **Stated cause for a local pick.**
  Under farm-first, a local grant now records the cause `no connected peer has free slots for it, and …`, followed by the figures the weighing compared.
  `localPickCause` builds that text, and `localPickLine` now renders the same text.

The package docs in `internal/gatecli/farmdoc.go` and the `GateHostFarmFirst` comment now describe the new behaviour.

## Design decisions

- The wait is bounded at the caller: each wait in `awaitPeers` lasts at most `FarmFirstWait`.
  A listener whose drain waits on a long active run therefore costs each farm-first run at most that window, and the run then goes local with a stated cause.
- A connected farm's down cause is dated from its connection and uses the existing redial grace.
  So a farm that stays down for a lasting reason, such as a missing tool, stops holding runs once that grace has passed.
  This reading applies to every host setting, not only farm-first:
  - A `farm`-host or kept-off run now waits out the grace instead of failing on the lease answer.
  - An `auto` run goes local at once, naming the farm's cause.
- Inside the weighing loop of `placeTier`, the route is read with no time waited.
  That loop only checks for a failed route and the candidate list, so its behaviour is unchanged.
- The rerun after a farm attempt with no verdict is unchanged: it still runs once on this machine and states that cause.

## Tests

- `lymnet/farmcore` `TestDecideRoute`: rows for a farm-first run that waits for an expected peer and a brief refusal, and one that runs here after two minutes.
- `internal/gatecli` `TestAwaitPeers`: a farm-first row that waits for a draining listener and starts it again.
- `TestPlaceTier_AcrossPeers`: a tier0 farm-first row that takes a peer's free slot with no weighing.
- `TestPlaced`: a farm-first row for the local pick's stated cause.
- `TestFarmListenerLifeCycle` gains a step against a real listener and farm server:
  1. It replaces the lym binary while a lease run holds the farm.
  2. It starts a `--host farm-first` call during the drain and waits for that call's wait line.
  3. It releases the lease run and checks that the call's tier6 run lands on the farm.

None of these were run in this change; the package tests run under the usual checks.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
