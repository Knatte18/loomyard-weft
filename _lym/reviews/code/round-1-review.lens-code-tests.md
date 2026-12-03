```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests through the code-tests lens.

**Critical behaviours and the tests that pin them**

1. **The loom start deadline refusal carries kind `driver_starting`** (`internal/loomcli/start.go:509-515`).
   - Pinned by: none.
   - `bootstrap_test.go:329` pins only `awaitRunLockDeadline → handshakeRefuse`. No test checks the envelope's `kind`.
   - If the kind is dropped, batten reads the refusal as a hard spawn failure again. That is the reported bug: the row shows `failed` while the inner run drives on.
2. **`childSpawnError` maps `driver_starting` to `ErrChildDriverStarting` and to no other sentinel** (`internal/battencli/wire.go:555`).
   - Pinned by: `TestChildSpawnError`, row `driver_starting_refusal_wraps_its_own_sentinel` (`wire_test.go:628-634`, checked at 735-737).
3. **A spawn refused with `ErrChildDriverStarting` yields with no error and writes no spawn confirmation** (`innerrun.go:519-548`).
   - Pinned by: `TestInnerRun_LateDriverIsAdoptedOnALaterCall`, first Call (`innerrun_test.go:161-167`). It fails on the old code, where the refusal is a hard error.
4. **A later Call adopts the driver once its driver lock is held, with no second spawn.**
   - Pinned by: `TestInnerRun_AdoptsARunningChildWithADriver`, row `HeldDriverLockIsAdopted` (`innerrun_test.go:644`), which already existed. The new test's second Call repeats it.
5. **Late-driver respawns count toward `respawnCap`, so stacked drivers stay bounded** (`innerrun.go:539-545`).
   - Pinned by: `TestInnerRun_RespawnCapStopsWithoutProgress`, subtest `ARespawnWhoseDriverIsStillStartingCountsTowardTheCap` (`innerrun_respawncap_test.go:182-197`). It fails on the old code.

**Findings**

1. **MEDIUM**, class `design`, at `internal/loomcli/start.go:509-515`.
   No test would catch the deadline refusal losing its `driver_starting` kind, and losing it brings back the fixed bug: batten fails the row while the inner run drives on.
   - Evidence: `internal/loomcli/bootstrap_test.go:329` asserts only the disposition. A grep of `internal/loomcli/*_test.go` finds no assertion of `StartDriverStartingKind` or of the new message.
   - The `wire_test.go` row starts from the kind already in the child's output, so it cannot catch loomcli dropping it.
2. **LOW**, class `design`, at `internal/battenshed/innerrun_test.go:707-739`.
   `TestInnerRun_LateDriverIsAdoptedOnALaterCall` is a narrow test, and existing tests already hold or could hold both its halves.
   - Its second Call, adoption once the driver lock is held, repeats `TestInnerRun_AdoptsARunningChildWithADriver`'s row `HeldDriverLockIsAdopted` (`innerrun_test.go:644`).
   - Its first Call, a yield with no confirmation, fits as a row in `TestInnerRun_SpawnsUntilASpawnIsConfirmed` (`innerrun_test.go:577-595`), with an outcome-and-error check added to that table.

**Tool calls**

- grep of the loomcli tests for the deadline, refusal and kind assertions, and a list of the battenshed test functions. The manifest had not read those test files.
- Read of `internal/battenshed/innerrun_test.go` lines 574-708, for the existing spawn-confirmation and adoption tables the new test overlaps. The manifest had only the diff hunk.

No throwaway repositories were created.
