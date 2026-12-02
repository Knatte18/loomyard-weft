---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/farmserve/update_test.go#TestBeginRefusesOnlyTheBuildsTheFarmRefusedForGood
    summary: The rewritten refusal table only repeats coverage other tests in the file already hold, now that the time-based refusal it existed for is gone.
    fix: "Delete TestBeginRefusesOnlyTheBuildsTheFarmRefusedForGood (internal/farmserve/update_test.go:88-123) whole. Its rows are held elsewhere: a refused build's exact cause through begin by TestACallerOfAnotherBuildIsGrantedNoRun/ARefusedUpdateRefusesTheCallersLeasesAndSaysWhy (update_test.go:162-190, which asserts state.Down == cause), each build's own cause by TestTheUpdateRecordKeepsEachRefusedBuildWithinItsBound (update_test.go:137-147), and begin taking an unlisted build by the begin preconditions of TestAnUpdateThatArrivesBrokenIsGivenUp (update_test.go:250) and TestASecondCallerAskingForAnUpdateWhileOneIsPendingIsRefusedAndClosedOnceItEnds (update_test.go:287). Every import the table uses stays used by other tests of the file. Unverified: that the covering tests still fail once begin stops refusing a build the record lists."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/farmserve/update_integration_linux_test.go:293
    summary: The redeploy comment omits that the farm can swap back to the first hub's old build before the listener stops, so the waits after it may pass through unasserted extra swaps.
    fix: "Replace the comment at internal/farmserve/update_integration_linux_test.go:293 with two lines: '// The first hub's build changes to the second hub's, as a deploy does, so the two callers ask for one build.' and '// Until its listener stops, the restarted farm may swap back to the first hub's old build; the waits below hold once both callers ask for the second hub's.' Leave the order of the steps as it is: stopping the first listener before active.Release() would end the active lease and the held request that the subtest asserts on through that listener."
---

### [LOW] The refusal table repeats coverage the file already holds

**Location:** `internal/farmserve/update_test.go:88`

**Issue:** With `updateRefusal` and the gap gone, the diff rewrites the old refusal table to drive `begin`.
What is left is only the refused-for-good lookup and an unlisted build being taken.
`ARefusedBuildStaysRefused` repeats `ARefusedUpdateRefusesTheCallersLeasesAndSaysWhy`, which reaches the same `begin` branch through `requestUpdate` and asserts the exact cause.
`EachRefusedBuildNamesItsOwnCause` repeats the per-build cause assertions of `TestTheUpdateRecordKeepsEachRefusedBuildWithinItsBound`.
`AnotherBuildIsTakenAtOnce` repeats the precondition `begin` calls of two other tests, and no row sets up a preceding swap, so it does not pin the no-gap behaviour its name suggests.
The repository keeps few broad tests, so a table whose rows other tests hold is a defect.

### [LOW] The redeploy comment omits the possible swap back

**Location:** `internal/farmserve/update_integration_linux_test.go:293`

**Issue:** After `active.Release()` the farm swaps to the second hub's build and restarts.
The first hub's listener still offers `own`, whose build id equals `built`, until `first.stopListener()` runs after `<-next`.
In that window the restarted farm can reach it and ask for `built`, and `begin` now takes it at once (`update.go:200-225`).
The final waits and `checkInstalled` still converge on the second hub's build, so the subtest's name holds.
But a reader of the comment expects exactly one swap, and the extra swaps make the subtest's runtime vary.
The lenses proposed stopping the first listener before the release.
That would end the `active` lease and the held request the subtest asserts on, both made through that listener, so the fix keeps the order and documents the window instead.

## Rejected

- Two-way door and `farm` blast radius: an older binary reading a record without `swapped` reads a zero time and takes updates at once, and this binary ignores a stale `swapped` key through `json.Unmarshal` (`internal/state/state.go:139`); `Options.UpdateEvery` was set by no flag or config, so no setting's meaning changed.
- Loosened checks: the dropped `takes at most one per 10m0s` wait and the `WithinTheBoundOfTheLastSwap` row assert behaviour the diff removes as the board entry asks, so neither is a loosened check.
- Flapping between two hubs of different builds: the board entry asks to drop the gap, and the change description names the trade-off; a finding against it would be a finding against the answer key.
