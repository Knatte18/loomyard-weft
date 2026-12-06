```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or fixes that is critical, find the test that would fail if it broke.

**Critical behaviours and the test that pins each:**
- **The dobby's scheduler gives a cancelled run no slot.** `internal/dobbyengine/starts_test.go:495`, the subtest "done and cancelled runs take no slot, get no pass and leave the state record", catches this. With `maxRuns = 1`, the ready task starts only if the kept-pair cancelled run is not counted. Before the fix, `runsInFlight` counted it and the start broke off.
- **A cancelled run is owed no pass, even with `FullPassOwed` in the record.** The same subtest (`starts_test.go:517`) asserts that only the ready task's first pass is spawned.
- **A cancelled run's state entry is dropped.** The same subtest (`starts_test.go:520`) asserts `len(runs) == 0` with `"kept": {FullPassOwed: true}` seeded.
- **`BuildView` gives a cancelled run no slot and leaves it out of `Runs`.** The `TestBuildView` row `ACancelledRunIsNotListedAndTakesNoSlotWhileItsKeptPairShows` (`view_test.go:194`) catches this: `Runs` is empty, and task `a` waits without `AtMaxRuns` under `MaxRuns: 1`.
- **`BuildView` still lists the kept pair after the cancelled run leaves `Runs`.** The same row expects `Kept: [{kept, exited}]`. This is the regression the moved `keptPair` loop guards against.
- **`HubSlots` leaves another dobby's cancelled run out of the hub count, so `beam.hub_max_runs` frees the place.** The `TestHubSlots` row `ACancelledRunWithItsPairKeptIsLeftOut` (`hubslots_integration_test.go:78`) expects `OtherRuns` 0. Before the fix the run was neither done nor ended, so it counted 1.
- **`countsAhead` and `runGoing` leave a cancelled run out.** No test pins these. A break would hold back a plan-ahead start or a fast-lane order, which lands no wrong code, loses no data and corrupts no record. That is not critical, so it is no finding.
- **The heartbeat line leaves a cancelled run out.** No test pins it. It is log output only a person reads, so it is exempt.

**Narrow tests:** none were added. Each case is a row or an extension inside the existing broad table test or subtest: `TestStartReady_RefusalsAndBackoff`, `TestBuildView` and `TestHubSlots`.

**Loosened checks:** none. The only change to an existing assertion is its message text, at `starts_test.go:521`.

**Findings:** none.

**Tool calls:** none. My inherited context held every test and every function I needed.

**Throwaway repositories created:** none.
