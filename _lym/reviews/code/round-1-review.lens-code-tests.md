```yaml
lens: code-tests
outcome: reported
```

I reviewed the diff's tests through the code-tests lens. I found two LOW findings, both of class `design`, and nothing BLOCKING.

**Critical behaviour → test that pins it**
- **A build refused for good stays refused** (`begin`, update.go:200), so a broken binary is not taken again: pinned by `TestACallerOfAnotherBuildIsGrantedNoRun/ARefusedUpdateRefusesTheCallersLeasesAndSaysWhy` (update_test.go:162). It goes through `requestUpdate` to `begin` (connection.go:160) and asserts `state.Down == cause`. `TestBeginRefusesOnlyTheBuildsTheFarmRefusedForGood` rows `ARefusedBuildStaysRefused` and `EachRefusedBuildNamesItsOwnCause` pin it too.
- **One update at a time** (`begin` sees `u.pending`): pinned by `TestASecondCallerAskingForAnUpdateWhileOneIsPendingIsRefusedAndClosedOnceItEnds` (update_test.go:276). The diff leaves it unchanged.
- **No update while the scheduler drains**: pinned by `TestBeginRefusesWhileTheFarmDrains` (update_test.go:340). Unchanged.
- **A farm-side failure closes the caller's connection after `updateRetryAfter`**:
  - The receive path is pinned by `TestACallerWhoseUpdateTheFarmCannotReceiveIsClosedWhenTheRetrySpanPasses` (update_test.go:308).
  - The put-in-place path is pinned by `TestACallerWhoseUpdateTheFarmCannotPutInPlaceIsClosedWhenTheRefusalLifts` (update_integration_linux_test.go:189).
  - The removed case `WithinTheBoundOfTheLastSwap` tested behaviour the diff removes, so dropping it loosens nothing.
- **An old update record that still has the `swapped` key reads, and its refused builds survive**: no test in this diff pins it. `updateRecord` is decoded by `state.ReadJSON` with the default `encoding/json`, which ignores unknown keys, and no production code calls `DisallowUnknownFields`. That is the PATTERN-tolerant-records guard, so I raise no finding.
- **A different build is taken right after a swap (the gap is gone)**: no test pins it. No row sets a recent swap, and the field is gone, so the gap cannot come back by accident. A delayed deploy lands no wrong code, loses no data and corrupts no record, so this is not a critical behaviour and is no finding.
- **The two-hub update converges on the deployed build**: pinned by `TestUpdate/ACallerOfAnotherBuildUpdatesTheFarmOnceItsActiveRunEndsAndHoldsEveryNewGrantTillThen` (update_integration_linux_test.go:242).

**Findings**

1. **LOW, design.** `internal/farmserve/update_test.go:88`: `TestBeginRefusesOnlyTheBuildsTheFarmRefusedForGood` duplicates coverage that other tests already hold.
   - `ARefusedBuildStaysRefused` duplicates `TestACallerOfAnotherBuildIsGrantedNoRun/ARefusedUpdateRefusesTheCallersLeasesAndSaysWhy` (update_test.go:162–189). That test drives the same `begin` refusal through `requestUpdate` and asserts the exact cause.
   - `EachRefusedBuildNamesItsOwnCause` duplicates `TestTheUpdateRecordKeepsEachRefusedBuildWithinItsBound` (update_test.go:143–147), which asserts each build's own cause.
   - `AnotherBuildIsTakenAtOnce` duplicates the `begin` calls that must succeed in `TestAnUpdateThatArrivesBrokenIsGivenUp` (update_test.go:250) and `TestASecondCaller…` (update_test.go:287). The "unlisted build is not refused" half is held by update_test.go:137.
   - Fix: drop the table and keep the three covering tests. Or, if a direct `begin` row is wanted, fold it into `ARefusedUpdateRefusesTheCallersLeasesAndSaysWhy`.

2. **LOW, design.** `internal/farmserve/update_integration_linux_test.go:288–299`: the server could swap back before the redeploy, so the `TestUpdate` subtest may pass through more swaps than it asserts.
   - The restarted farm server comes up as the dirty build. The first hub's listener still holds `own` until `first.stopListener()` at line 294, which runs only after `&lt;-next` returns.
   - In that window, the restarted server can dial the first listener, ask for `own`, and swap back at once now that the gap is gone. Redeploying with dirty then causes another swap.
   - The final `WaitState` and `checkInstalled` still converge within the one-minute wait, so I see no false pass of the name's claim. But the test no longer shows that the update happened exactly once, and the extra swaps make its runtime vary.
   - Fix: stop the first listener before releasing `active`, then redeploy it, so no caller of `own` is up when the server restarts.

Tool calls:
1. Read `requestUpdate` in connection.go and grepped tests for tolerant-record checks. I needed to confirm that `ARefusedUpdate…` reaches `begin`, and the manifest did not include connection.go.
2. Grepped for `DisallowUnknownFields` across `internal`, to confirm that the legacy `swapped` key is ignored on read. The manifest included `state.ReadJSON` only up to the file read.

I created no throwaway repository.
