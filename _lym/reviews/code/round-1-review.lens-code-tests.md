```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, find the test that pins it.

**Per behaviour, the test that pins it**

1. `dobbyWatchDirs`:
   - The run's directory and the pair's status directory name the run: pinned by `TestDobbyRuns_PairAtItsOwnAnchor`, `internal/beamcli/dobbypairanchor_test.go:115-120`.
   - The hibernate request directory names no run: pinned by the same test, `:111`.
   - The board, pause and runs-root directories naming no run: no direct row; they are the zero value. Not a finding.
2. `watchSet.forward` records the slug, or `All` for an unnamed directory: pinned by `TestOpenDobbyWatch_ReportsTheRunsThatChanged`, `internal/beamcli/dobbywatch_test.go:311-322`.
3. `watchSet.take` forgets what it returned: **none** (F1).
4. `daemon.run` stores the watch's `changed` func (`loop.go:346`): **none** (F2).
5. `listRuns`:
   - Named-slug narrowing: pinned by `AChangeNamingOneRunReadsThatRunAlone`.
   - `changes.All`: pinned by `AChangeThatMayTouchEveryRunReadsEveryRun`.
   - Probe tick: pinned by `AProbeTickReadsEveryRun`.
   - No change keeps the views: pinned by `ATickWithNoChangeKeepsEveryView`.
   - A named run that left drops out: pinned by `ANamedRunNoLongerListedLeavesTheListing`.
   - A pass exit names its run: pinned by the subtest "a pass exit names its run".
   - A failed `RunsOf` forces a full read next tick: pinned by the subtest "a failed listing has the next tick read every run".
   - `owesAll` forces a full read: **none** (F3).
   - A tick after held scheduling forces a full read (`loop.go:792-794`): **none** (F3).
   - A failed full `Runs` sets `listingKept` false: **none**; it shares the failed-listing subtest's purpose. Folded into F3.
   - A nil `changed` with a non-nil `RunsOf` reads as `All`: **none** (F3).
   - A nil `RunsOf` keeps the full listing: pinned implicitly by every existing pass and loop test, which leave `RunsOf` nil.
6. `mergeListing`:
   - Fresh view replaces the kept one; a named run missing from fresh is dropped: pinned by the rows above.
   - A fresh run the kept listing lacks goes at the end: **none** (F4).
7. `RunListing`:
   - Owners read once per listing: pinned by `TestRunListing_ReadsEveryRunAgainstItsFirstBoltReading`, `runread_integration_test.go:108-114`.
   - Board-entry lookup by slug through `ReadTasks`: pinned indirectly through `DobbyRuns` by `TestDobbyRuns_PairAtItsOwnAnchor`'s Run/Verdict rows over ended entries (`dobbypairanchor_test.go:325-335`). `TestRunListing`'s own equivalence assertion never reaches it (F5).
   - Identity read once: none; low value, not raised.
8. `DobbyRunsOf`:
   - Filters to the dobby's runs: pinned through `DobbyRuns` by the existing `dobbyruns_integration_test.go` and `dobbypairanchor_test.go` rows.
   - A named slug with no run in the prime is left out: **none** at the real module (F6).
9. `DobbyRuns` refactored onto `DobbyRunsOf`: pinned by the existing `DobbyRuns` integration tests.
10. `RunsOf` seam wiring in `beamcli/dobbydeps.go:454-460`: none; it is plain delegation and not raised.
11. `gatecli` `callEnv` clearing `LYM_` variables, and the wait for the farm's connection: test-support changes, pinned by `TestFarmRunMatchesLocal/PrebuiltCarriesTheCallersIdentity` itself. Nothing is loosened: `awaitState` is added, and the error message only gains the output.

**Findings**

- **F1 — LOW, design.** Location: `internal/beamcli/dobbywatch.go:165-176` (`take`). No test fails when `take` stops clearing `changedAll` or `changedRuns`. In `TestOpenDobbyWatch_ReportsTheRunsThatChanged`, the second `awaitChanges` (`dobbywatch_test.go:322`) checks only that `All` is set, and gathered slugs are merged across takes, so a stale slug or a stuck `All` passes. Fix: add an assertion that a take after the drained signal returns an empty `WatchChanges`. Evidence: `dobbywatch_test.go:290-322`.
- **F2 — LOW, design.** Location: `internal/dobbyengine/loop.go:346`. No test drives `Deps.Watch` returning a non-nil `changed` through `daemon.run`. Every loop test passes `nil` (`loop_test.go:105,114`; `loop_worktreegone_test.go:56`), and the narrowed harness sets `d.changed` directly (`passes_test.go:248`). Dropping the assignment would silently restore a full read on every tick. Evidence: the cited lines.
- **F3 — MEDIUM, design.** Location: `internal/dobbyengine/passes.go:308-311` and `loop.go:792-794`. These goal-named full-read conditions have no row in `TestDrivePasses_ReadsAgainOnlyTheRunsThatChanged`, or anywhere else:
  - a tick owing every run a full pass (`d.owesAll`);
  - a tick after one that held its scheduling (`listingKept=false` on `!scheduling`);
  - a nil `changed` with `RunsOf` set;
  - a failed full `Runs` listing.

  Deleting `d.owesAll` from the condition, or the `!scheduling` reset, fails no test. Fix: add rows for owes-all, held-scheduling, nil-changed and a failed full listing. Evidence: `passes_test.go:282-350`.
- **F4 — LOW, design.** Location: `internal/dobbyengine/passes.go:204-208` (`mergeListing` appending fresh runs the kept listing lacks). No row names a run that is absent from the kept listing but present in `RunsOf`'s answer, such as a run left out on an earlier narrowed read that then reads again. Dropping that loop fails no test. Evidence: `passes_test.go:289-293` (every row starts from both runs listed).
- **F5 — LOW, design.** Location: `internal/pairteardown/runread_integration_test.go:115-122`. The assertion that `Read` equals `ReadRun` takes its expected value from `ReadRun`, which shares `runReader.read` with the code under test. Over a pair with no board entry (`hubforge.AddPair` writes none, `internal/hubforge/hub.go:485-509`), both sides take the not-found board path, so the board lookup `NewRunListing` replaces (`ReadTasks`/bySlug vs `OpenHub`/`GetTask`) is never compared. The assertion adds nothing the `DobbyRuns` rows don't already pin. Fix: drop the assertion, or give the run a board entry with a done or empty status and assert the literal `Released`/`BoardDone` values. Evidence: `runread_integration_test.go:90-122`.
- **F6 — LOW, design.** Location: `internal/battencli/dobbyreads.go:276-307` (`DobbyRunsOf`). The new contract "a slug that names no such run is left out" has no test at the real module. Every `DobbyRunsOf` call in tests goes through `DobbyRuns`, which passes only slugs `shedrun.List` returned. The narrowed path's named-but-removed run (`ClearDoneRun`) is pinned only against the fake `RunsOf` in `passes_test.go:257`. Evidence: the grep of callers in the manifest, where only `dobbydeps.go:455` calls `DobbyRunsOf` directly.

**Tool calls**

1. `passes_test.go` `passFake`/`passHarness` (`newPassHarness`, `tick`, `spawnsOf`): to learn whether the fake's passes exit at once and how the harness ticks. Not in the manifest.
2. `passFake.spawn` and the `hubforge.AddPair` locator: to confirm the exit is immediate and find `AddPair`. Not in the manifest.
3. `hubforge/hub.go` `AddPair`/`AddPairWith`, plus a grep for narrowed-listing tests: to learn whether the pair gets a board entry and whether held-scheduling or owes-all rows exist. Not in the manifest.
4. A grep of `dobbyruns_integration_test.go` and `dobbypairanchor_test.go` for board-status assertions: to learn whether the listing's board-found path is pinned elsewhere. Not in the manifest.
