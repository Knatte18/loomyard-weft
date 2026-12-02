```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or changes, find the test row that would fail if it broke.

**Behaviour → test that pins it**
1. `runplan.Progress` returns nil for a nil state → `TestProgress/NilState` (`internal/runplan/progress_test.go`).
2. `Progress` lists partition batches in order, then the records the partition lacks by number → `TestProgress/PartitionOrderWithEachPhase` and `TestProgress/RecordsOutsideThePartitionFollowByNumber`.
3. Partition batch with no cards is skipped (`progress.go` `len(pb.Cards) == 0`) → none. It is a single branch and nothing critical.
4. A record's cards win over the partition's → `PartitionOrderWithEachPhase`, batch 3 (`03-c` against the partition's `03-c, 04-d`).
5. A record with no cards falls back to `NN-&lt;slug&gt;` → `RecordsOutsideThePartitionFollowByNumber`, batch 9 (`09-old`).
6. `BegunAt` falls back to `SpawnedAt`; a malformed stamp gives zero; `EndedAt` is read only when terminal → `PartitionOrderWithEachPhase`, batches 3 and 5.
7. `CarriedBegunAt` precedence: prior `BegunAt`, then prior `SpawnedAt`, then now in UTC → `TestCarriedBegunAt`, all four rows. Expected values are literals, so nothing is tautological.
8. `MarkTerminal` sets `Terminal`, `Status` and `EndedAt` → none directly, and no engine test asserts `EndedAt`. A grep of `internal/websterengine` and `internal/weaverengine` tests for `BegunAt|EndedAt|MarkTerminal` finds nothing.
9. Engines stamp the times:
   - Weaver `beginBatch` `BegunAt`, Webster `BeginBatch` and `recoverSpawn` carrying it over, and the `EndedAt` stamp at all six terminal sites → none.
   - These records feed only a display, and none of them lands wrong code, loses data or corrupts run state if it breaks. Under the rubric's test-economy rule ("A missing test for any other single case … is no finding") this is not a finding.
10. `overviewBatchLines` count line (done, total, left; a failed batch counts as left) → `TestOverviewRunCells`, both new rows (`internal/battencli/overview_test.go:120-152`).
11. `overviewBatchState` cases → both new rows of `TestOverviewRunCells`:
    - waits;
    - terminal with duration;
    - terminal without `EndedAt` (word alone);
    - asks the parent;
    - stopped while the child row is not running;
    - running with elapsed time.
12. The state column is padded to the widest state → first new row (`"04  asks the parent  04-d"` against `"01  done 14m         …"`).
13. `overviewRunCells` passes `ChildBatches` only at the Weave row → the new rows, plus the existing Weave row without batches (line 117: `Batches` stays nil).
14. `DobbyLines` draws batch lines under the run line, double-indented → `TestDobbyLines`, the `flying` row (`overviewdobby_test.go:54,329-330`).
15. `poll` and `resolveChildImplementer` wire `pairImplementer`'s state into `run.ChildBatches` → none. The `Of` tests (`overview_test.go:403-562`) never reach a child at Weave with a state file. This is display wiring, not critical, so no finding.
16. `pairImplementer` returns a third value, which `fixerTimeout` ignores → existing `fixerTimeout` coverage. The signature change is compile-checked.

**Findings**

None. Every uncovered behaviour above (items 3, 8, 9, 15) is display-only and guards nothing the rubric counts as critical. The rubric makes a missing test for such a case no finding, and at most MEDIUM even if it were critical. No new test duplicates another, none is tautological, and none asserts static prose.

Throwaway repositories created: none.

Tool calls:
1. Grep of engine, battencli, beamcli and runplan tests for `BegunAt|EndedAt|MarkTerminal|CarriedBegunAt`, and for `NewDobbyRunCells`/`.Of(` callers. My context had not searched for test files that assert the stamps or drive the poll path.
2. Grep of `overview_test.go` for Weave and `ChildImplementer` uses, to check whether any `Of`-level test drives the Weave poll. My context held only the diff hunks of that file.
