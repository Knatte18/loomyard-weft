```yaml
lens: code-tests
outcome: reported
```

**Critical behaviours and the tests that pin them (lens: code-tests)**

1. A compact that ended without completing leaves compacting when a turn end is read after the typed `/compact` and no boundary is found. Pinned by `TestCompact_UnfinishedCompactAbortsAndAQueuedClearRunsNext/InterruptedCompactFollowedByATurnEnd` (`internal/orchengine/watcher_compact_test.go:651-655`, asserted at 672).
2. The timeout abort marks the session at rest, so a queued request runs with no fresh turn end. Pinned by `.../CompactUnfinishedPastTheHandoffTimeout` (`watcher_compact_test.go:656-659`, 675-678). Before the diff this case stayed idle with the request unserved.
3. A held hard cap yields to a pending request. Pinned by both rows of the new test: `LastDeferral` holds the hard cap, the cap is still over threshold, and the request starts (`watcher_compact_test.go:676`).
4. The queued clear runs through to `/clear` with no second compact. Pinned by the new test at `watcher_compact_test.go:679-686`.
5. A requested cycle is never held after a timeout, and the automatic hold still works. Pinned by existing tests that still pass: `TestCompact_TimeoutDoesNotHoldRequestedCycle` (`watcher_compact_test.go:726-749`), `TestCompact_TimeoutReturnsToIdleAndHoldsAutomaticTriggers` (584-635) and `TestCompact_TimeoutHoldsSoftTrigger` (691-).
6. The turn-end abort must not fire on a healthy compact. Two guards protect that: the boundary search runs first, and a turn end at or before the compact's sending second never counts. **None** pins either guard (finding 1).
7. `LastDeferral` set on the turn-end abort, and `RestAfterAbort` cleared at enter, cycle start and fresh launch: no test pins these. Neither break lands wrong code or corrupts state, since creel's idle check still guards the pane, so there is no finding.

The new test is one table test with two rows, and it shares no coverage with the existing timeout tests: they drive a fresh turn end and no queued request. No narrow-test finding.

**Findings**

1. **MEDIUM · design · `internal/orchengine/watcher_compact_test.go:641`**
   - **Summary:** No test covers either misfire guard of the new turn-end abort, so a break would abort a healthy compaction. One guard is that a boundary found together with a later turn end still completes the phase. The other is that a turn end at or before the `/compact`'s `SendingAt` second never aborts it.
   - **Why both are unpinned:**
     - Every boundary test drives its turn ends only through the fake transcript (`landBoundaryFollowedBy`, `watcher_compact_test.go:61-64` and 175/188/196). No hook Stop with a time reaches `w.seen.turnEnds`, so moving the turn-end check ahead of the boundary search in `tickCompacting` (`watcher_compact.go:575-612`) fails no test.
     - `TestCompact_DeferTurnEndWhileCompactingChangesNothing` (`watcher_compact_test.go:828-840`) reads a turn end in compacting, but `stop()` builds it with a zero `At` (`watcher_test.go:222-224`). It passes on the zero-time rule alone, so dropping the `ev.At.Unix() &gt; sendingAt.Unix()` comparison in `turnEndAfterSending` (`watcher.go:787`) fails no test.
   - **Damage from either break:** the cycle aborts while the compaction ran or is running. `CycleCount` and `CompactionBaseline` are left wrong and the reload is skipped.
   - **Fix:** add two rows to the new table test, or to `TestCompact_CompletesOnBoundaryAfterEntryAndIdle`:
     - a boundary after entry plus an `endTurn` with `At` past the sending time, expecting resuming with `CycleCount` 1;
     - a timed Stop at the sending second, expecting the phase still compacting.

Tool calls:
- grep for turn ends, `reachCompacting` and test names in `watcher_compact_test.go`: the context lacked the existing tests that drive turn ends during compacting.
- Read of `watcher_compact_test.go:726-840`: needed the bodies of the requested-cycle, restart and defer-while-compacting tests.
- grep for the `stop()` helper in `watcher_test.go`: needed whether its events carry a time.
- Read of `watcher_compact_test.go:164-218`: needed whether the boundary-completion test reads hook turn ends.

No throwaway repositories created.
