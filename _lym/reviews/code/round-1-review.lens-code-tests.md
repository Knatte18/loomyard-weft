```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each behaviour the diff adds or changes, I named the test row that fails if it breaks.

**Per behaviour, the test that pins it:**
1. **A push under a registered root is recorded by that test's recorder** (`pushRecorderFor` and `recordOrSpawnPush`, `export_test.go:473-489`). Pinned by the positive count assertions:
   - `TestCommit_InvokesPushRecorder`, rows PrimePushesRecordsSideOnly and TaskPairPushesBothSides (`commit_integration_test.go:~103,~135`)
   - `TestCommit_PartialFailure_WarpLandsWeftCommitFails` (`commit_partial_integration_test.go:~64`)
   - `TestSpawnStatusPush` `requireOneCall` (`spawn_status_integration_test.go:47-58`)
   - `TestReconcile_RecordsMarkersOfMarkerlessWefts`/MarkerlessWefts…, through its `recorder`

   Covered.
2. **`record` returns `Err`, which becomes the seam's result** (`export_test.go:438-450`). Pinned by `TestSpawnStatusPush`/TaskPairNamesBothSides, the `SpawnPairPush` failing-spawn assertion (`spawn_status_integration_test.go:~85-90`). Covered.
3. **Each test's pushes go to its own recorder while tests run in parallel** (keying by root). Pinned only indirectly: the parallel positive-count rows above would see 0 or 2 calls if pushes crossed roots. Covered.
4. **The recorder is dropped on cleanup** (`swapPushRecorder` cleanup, `export_test.go:531-537`). No row fails if the delete is broken. Roots are unique per test temp dir, so a leaked entry only grows the map and misroutes nothing. I'm not raising this as a finding: it's test-support hygiene with no observable effect.
5. **A request no recorder covers is spawned as in production** (fall-through to `SpawnDetachedPush`). No test drives an uncovered request through `recordOrSpawnPush`. Under a test binary `SpawnDetachedPush` only returns `ErrSpawnUnderTest` or nil (`spawn.go:32-41`), which `TestSpawnDetachedPush_SkipEnvAndEmptyPaths` already pins directly. Behaviour is unchanged from the base, so this isn't a gap.
6. **The link-resolved spelling of a root is covered** (`EvalSymlinks` branch, `export_test.go:524-526`). No row reaches it:
   - `copyTemplate` already resolves the hub root (`internal/hubforge/template.go`, `filepath.EvalSymlinks(tb.TempDir())`).
   - On Linux `t.TempDir()` under the `tmuxkit` run dir is not a link.

   So `resolved != root` never holds in any run. This is finding F2.
7. **The `anchorMoverTemplate` start state matches the old per-row `newAnchorHub` + `AddPair(mover)`.** Pinned by every `TestAnchorChange` row that now calls `newMoverHub` (`anchorchange_integration_test.go:252-721`): each asserts the mover's wiring, weft head and record against its start state. Covered.
8. **The tests newly marked parallel stay isolated.** This is a property of the tests themselves; the parallel rows' exact-count assertions would catch cross-talk. Covered as in item 3.

**Findings**

- **F1.** Severity LOW, class design.
  - Where: `internal/fabricengine/export_test.go:478-486` (`pushRecorderFor`), as used by the negative "no push" assertions:
    - `commit_integration_test.go`, row UnresolvablePrimeFailsBeforeCommitting (`len(recorder.Calls()) != 0`, ~line 162)
    - `commit_partial_integration_test.go:~110` (`TestCommit_PartialFailure_WarpCommitFails`, "want 0")
    - `teardownlock_integration_test.go:214,231` (FailedRemove… rows)
  - Summary: these assertions now only see pushes whose `WeftPath` or `WarpPath` lies under the registered root.
    - A request with both paths empty is skipped by the `path == ""` continue and goes to `SpawnDetachedPush`, which returns nil.
    - A request outside the root goes the same way.
    - The base's whole-process recorder caught both, so a regression that spawns such a push on a failure path now passes these tests.
    - No `Loosened-Check:` trailer names this; `git log` over the range shows none.
  - Evidence: `export_test.go:478-486` (empty-path skip, root-only match) and `spawn.go:32-41` (empty paths return nil, others return `ErrSpawnUnderTest`, both swallowed by `commit.go:149` `_ =`).
  - Fix: have `recordOrSpawnPush` hand an uncovered request to a recorder whose root holds the fixture's other side. Alternatively, have the negative rows also assert that no request at all reached the seam: record each unmatched request in a package-level list that the negative rows check by their own paths, or fail the test on an empty-path request.

- **F2.** Severity NIT, class design.
  - Where: `internal/fabricengine/export_test.go:524-526` (the `swapPushRecorder` `EvalSymlinks` branch).
  - Summary: no test run reaches the link-resolved root registration.
    - `copyTemplate` passes an already-resolved hub path.
    - The commit fixtures' `t.TempDir()` is not under a link on the platforms the gate runs.

    So the branch's behaviour (covering a request spelled through the resolved path) has no row that fails if it breaks.
  - Evidence: `internal/hubforge/template.go`, `copyTemplate` (`root, err := filepath.EvalSymlinks(tb.TempDir())`); `export_test.go:524-526`.

I made no tool calls; everything above came from the inherited context.
