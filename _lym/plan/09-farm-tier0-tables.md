# Card 9 — farm-tier0-tables

**Create:**
- `plan:internal/gatecli#TestPlacement` -> `func TestPlacement(t *testing.T)`
- `plan:internal/gatecli#TestListener` -> `func TestListener(t *testing.T)`

**Delete:**
- `internal/gatecli#TestPlaceTier_FarmRequestLostWithTheFarm`
- `internal/gatecli#TestPlaceTier_AcrossPeers`
- `internal/gatecli#TestPlaceTier_AKeptOffRunTriesAPeerBackFromARedialAgain`
- `internal/gatecli#TestPlaceRun_AKeptOffRunWhoseLeaseRanNothingIsPlacedOnTheNextPeerAndNeverHere`
- `internal/gatecli#TestPlaceTier_AThrottleSetDuringAFarmWaitAsksAgainUnderIt`
- `internal/gatecli#TestPlaceRun_ARunKeptOnThisMachineSaysWhy`
- `internal/gatecli#TestPlaceRun_ABarredRunSaysWhyOnlyWhenTheCallAsksForTheFarm`
- `internal/gatecli#TestPlaced_ALocalGrantWithTheFarmGoneSaysTheFarmWentDown`
- `internal/gatecli#TestListenerLeaserFarm_ACallThatAsksForTheFarmAwaitsAnExpectedDial`
- `internal/gatecli#TestListenerLeaserFarm_ADrainingOrAbsentListenerIsPending`
- `internal/gatecli#TestListenerLeaserFarm_AFarmOfAnotherPeerThanTheChosenOneIsRefused`
- `internal/gatecli#TestRereadListenerConfig`
- `internal/gatecli#TestListenerDrainCause`

**Uses:**
- `internal/gatecli#scriptedLeaser`
- `internal/gatecli#heldLease`
- `internal/gatecli#waitingLeaser`
- `internal/gatecli#redialSignal`
- `internal/gatecli#droppedLease`
- `internal/gatecli#lineSignal`
- `internal/gatecli#writeFarmMachineRecord`

**Intent:** Fold the narrow `tier0` farm tests of `farmchoice_test.go` and `farm_test.go` into one table per concern (D4).

- **`TestPlacement`**, `tier0`, in `farmchoice_test.go`, holds every case of the eight `TestPlace*` tests as rows.
  A row names the call it makes (`placeTier`, `placeRun` or `placed`), the leaser it scripts from the file's fakes, its peers, kept-off and throttle setup, and what it wants:
  the machine and cause of the placement, the line written, the leaser's requests.
  The throttle case sets the state-home env, so that row runs without `t.Parallel` and the top-level test does not call it either; every other row calls `t.Parallel`.
  When `farm-keep-runs-on-septim` has landed first, its `tier0` farm-first case is a row here too (the parent's added decision).
  `TestAwaitPeers`, `TestAwaitPeers_AListenerThatCannotStartEndsTheWaitWithItsCause`, `TestNotePlacement_…` and `TestFarmDependencies` are not placement tests and are not folded here.
- **`TestListener`**, `tier0`, in `farm_test.go`, is the one table D4 names over the listener leaser and the listener config.
  A row names its call:
  `listenerLeaser.Farm()`, with its fixed `now`, listener record and wanted error, for the rows of the three `TestListenerLeaserFarm_*` tests (the awaited dial, the draining or absent listener, the farm of another peer);
  `rereadListenerConfig`, with its config files and wants, for `TestRereadListenerConfig`'s rows;
  or `listenerDrainCause`, with its inputs and wanted cause, for `TestListenerDrainCause`'s rows.
  A row leaves the fields of the other calls at their zero values, which no call reads.

Every row of each deleted test is kept.
Each table has one loop, so the package's count falls by eighteen: thirteen tests and their nine `Run` calls become two tests and two loops.
The two tables add under 0.1 s to one `tier0` run, the in-process listener of the leaser rows included.

**ImpactSummary:** Test-only; thirteen tier0 tests become two tables over the same fakes and the same production calls.
