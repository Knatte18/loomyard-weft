---
verdict: APPROVED
findings:
  - id: F1
    severity: NIT
    class: consistency
    location: internal/fabricengine/export_test.go#swapPushRecorder
    summary: swapPushRecorder and SwapPushRecorderForTest no longer swap the push seam, they register a recorder for a root, and the pushRecorder.Err comment still speaks of the swapped seam
    fix: "Rename swapPushRecorder to registerPushRecorder and SwapPushRecorderForTest to RegisterPushRecorderForTest in internal/fabricengine/export_test.go, with one replace_all Edit per file over every caller: commit_integration_test.go, commit_partial_integration_test.go, reconcile_migrates_markers_integration_test.go, spawn_status_integration_test.go and teardownlock_integration_test.go (all in internal/fabricengine). Update both doc comments to open with the new names. Change the comment on pushRecorder.Err from \"Err is returned by the swapped push seam, nil unless a test sets it.\" to \"Err is returned for each recorded push, nil unless a test sets it.\""
    origin: handler
---

The diff makes the change the board entry asks for.
`TestAnchorChange`'s rows copy a template that already holds the pair `mover`, so each row no longer runs `hubforge.AddPair`.
The push recorder is keyed by a root the test owns, so the commit, partial-commit, status-push and marker-reconcile tests now run in parallel.
No package split was made, and no speedup figure is claimed.

### [NIT] The recorder helper keeps a name for an operation it no longer does

**Location:** `internal/fabricengine/export_test.go#swapPushRecorder`

**Issue:** `swapPushRecorder` used to replace `spawnDetachedPushFn`, but now the binary's `init` sets the seam once and the helper only adds a recorder to the registry for `root`.
The name, its re-export and the `pushRecorder.Err` comment ("returned by the swapped push seam") still describe the old swap.
So a reader looking at a test that calls `SwapPushRecorderForTest` beside `t.Parallel()` sees what looks like the very conflict the old `// Serial:` comments warned about.

## Focus questions settled

- `pushRecorderFor` and the roots:
  - Every root is a per-test directory: the commit fixtures' `filepath.Dir(warpPath)` and the hub tests' `h.Path`.
  - Go makes each test's and subtest's temp directory as its own top-level `MkdirTemp`, so no root nests inside another.
  - At most one recorder therefore matches, and the map's iteration order cannot route a push to the wrong recorder.
  - Every push the tests assert on lies under its own fixture's root:
    - the commit fixture's warp, weft and records sibling share `filepath.Dir(warpPath)`;
    - the pair worktrees lie under `h.Path`, which `copyTemplate` already resolves through `EvalSymlinks`.
- The `init` dispatcher:
  - The only other code that swaps the seam is the two rows of `TestCoalesceFlagged_PendingFlags` (`coalesce_test.go:297`, `:353`).
    That test is serial, so it runs before any parallel test, and it restores the dispatcher.
  - A push that no recorder covers reaches `SpawnDetachedPush`, which returns `ErrSpawnUnderTest` in a test binary and starts nothing, the same as at the base.
- Parallel tests:
  - The newly parallel commit tests share no process-wide state.
  - The partial-commit tests make the weft commit fail through an `index.lock` file in their own fixture, not through a package hook.
  - `recorder.Err` is written and read on the test's own goroutine, and the push it affects is called synchronously.
  - `TestRemove_TeardownLockAgainstThePairsPush` stays serial, and its comment names the package-level hooks that keep it so.
- `anchorMoverTemplate`:
  - The template commits `sub/` and `other/` and then forks `mover`, the order the rows used.
  - The rows that add `stayer` or re-anchor the prime still do so after `mover` exists.
  - The no-op row and the integration rows keep `newAnchorHub`.
  - The refusal rows still share one hub, built from the mover template.
  - A `Registration` build that calls `AddPair` already exists in `internal/loomcli/projectrecord_integration_test.go`.
- Assertions: none was removed or widened. The removed `// Serial:` comments and the reconcile file's header line gave only the push-seam reason, which the change makes obsolete.
- Scope: every change traces to the entry's levers. Neither commit message nor the change description claims a timing figure.

## Rejected

- Three lenses reported that the "no push" assertions are narrowed because `pushRecorderFor` skips both-empty requests and requests outside the root (lens:code-correctness, lens:code-tests, lens:code-affected-set; LOW). Rejected for two reasons:
  - A request with both paths empty is a no-op that `SpawnDetachedPush` returns from without forking, so "spawns no push" still holds.
  - The failure paths in question can only build their request from the fixture's own worktrees, which lie under the registered root. A regression that pushed them would still be recorded and fail the assertion.
- lens:code-tests F2 (NIT): no test reaches `swapPushRecorder`'s `EvalSymlinks` branch. Rejected: it is test-support code, not a behaviour under test. It matters where the temp directory sits under a link, as on macOS, and no row needs to pin it.
