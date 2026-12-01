```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on a concrete input.

**Per function or branch: the case I ran, and the result**

- `pushRecorder.record` (export_test.go:438): a request on a recorder whose `Err` is nil, then one whose `Err` is set. It appends the call and returns `Err`, both under `r.mu`. Correct.
- `init` (export_test.go:460): the seam becomes `recordOrSpawnPush` before any test runs. The serial `TestCoalesceFlagged_PendingFlags` rows save the seam, swap it and restore `recordOrSpawnPush` on cleanup (coalesce_test.go:297-299, 353-355). They run in the serial phase, before any parallel test. Correct.
- `recordOrSpawnPush` with a covered request: it records the request and returns `Err`. Correct.
- `recordOrSpawnPush` with a request outside every root: it falls through to `SpawnDetachedPush`. In a test binary that returns `ErrSpawnUnderTest` (spawn.go:39-41), so no real process starts, as before. Correct.
- `recordOrSpawnPush` with both paths empty: `pushRecorderFor` skips empty paths and returns nil, and `SpawnDetachedPush` returns nil. The whole-process recorder used to record such a request; now nothing does. A "want no push" assertion no longer sees a stray request with empty paths. Finding 1.
- `pushRecorderFor`, `filepath.Rel` cases, root `/r/TestX123`:
  - path equal to root gives `.`: matched.
  - `/r/TestX123/001-weft` gives `001-weft`: matched.
  - sibling `/r/TestX1234` gives `../TestX1234`: rejected.
  - a relative path against an absolute root makes `Rel` fail: skipped.
  - Correct in every case.
- `pushRecorderFor`, map order: roots are per-test temp dirs. Go creates each test's and subtest's temp dir as its own top-level `MkdirTemp` under TMPDIR, so no root nests in another and at most one recorder matches. Random iteration order cannot pick a wrong recorder. Correct.
- `swapPushRecorder`:
  - When `EvalSymlinks` fails or returns the same path, only `root` is registered. When it returns another path, both spellings are.
  - Cleanup deletes exactly the keys it added.
  - Calling it twice on one root would let the second recorder replace the first, but no caller does that. Correct.
  - The fixture roots hold every push path:
    - commit fixtures: `filepath.Dir(warpPath)` holds the warp dir, the weft dir (another `t.TempDir` of the same test) and the records sibling `RecordsWorktree` returns (commit_integration_test.go:108-111, 180).
    - hub tests: `h.Path` holds every pair worktree.
    - `copyTemplate` returns a symlink-resolved root (template.go `copyTemplate`).
- Recorder `Err` set after registration (spawn_status_integration_test.go `TaskPairNamesBothSides`): the test goroutine writes it, and `SpawnPairPush` reads it synchronously on that goroutine under `r.mu`. No race. Correct.
- `commitAnchorTargets` and the `anchorMoverTemplate` Build: they commit `sub/` and `other/`, then call `AddPair(mover)`, the order the rows used. The rows that add `stayer` or re-anchor the prime still do so after the mover exists, as before. Production fabricengine writes nothing outside the hub (grep found no per-user state paths), so relocating the copy loses nothing that `Add` wrote. Correct.
- `newMoverHub`: a plain `CopyRegistered` of the template. Correct.
- Tests now parallel:
  - The commit and partial-commit tests use per-test fixtures. The partial tests inject failures through per-repo `index.lock` files, not package hooks (commit_partial_integration_test.go:17-20).
  - The reconcile rows build their own hubs. `mustGit` takes no `t`.
  - `TestSpawnStatusPush`'s rows stay sequential on one hub.
  - Correct.

**Findings**

1. LOW, design, internal/fabricengine/export_test.go:473-488 (`pushRecorderFor`). A push request whose `WarpPath` and `WeftPath` are both empty, or which names a path outside the registered root, is no longer recorded. The old whole-process recorder caught any push. The "want no push" assertions can now pass while a push was in fact requested:
   - commit_integration_test.go `UnresolvablePrimeFailsBeforeCommitting`
   - commit_partial_integration_test.go:90
   - teardownlock_integration_test.go:214, 233

   Evidence: export_test.go:478-484 skips empty paths, and spawn.go:36-38 returns nil for such a request with nothing recorded.

Tool calls:
1. Grepped production fabricengine for per-user state paths, to check whether a pair added in the template writes state outside the hub that a relocated copy would lose. The manifest did not cover `Add`'s side effects. Also grepped `TestReconcile_RecordsMarkersOfMarkerlessWefts`'s first row for recorder use, to see whether its pushes are asserted positively; my context lacked lines 66-118.
