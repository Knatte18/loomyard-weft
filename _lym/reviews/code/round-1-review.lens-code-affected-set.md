```yaml
lens: code-affected-set
outcome: reported
```

**Lens: code-affected-set.** For each change, I traced what it touches outside the changed lines.

**Affected set, change by change**

1. **`swapPushRecorder(t)` became `swapPushRecorder(t, root)`, re-exported as `SwapPushRecorderForTest`.**
   - Callers: the commit, partial-commit, status-push, marker-reconcile and teardown-lock tests in `internal/fabricengine`. All of them were updated in the diff.
   - No caller exists outside `internal/fabricengine`; a grep over `internal` and `cmd` found none.
   - Its doc comment drops "must not use t.Parallel". That fits the new behaviour.
   - Covered.
2. **`init` now points `spawnDetachedPushFn` at `recordOrSpawnPush` for the whole test binary.**
   - `commit.go:49` says "tests swap it for a recorder". That is still true in substance.
   - The `coalesce_test.go:297-299` and `:353-355` swaps capture `original`, which is now the dispatcher, and restore it. `TestCoalesceFlagged_PendingFlags` (`coalesce_test.go:176`) is serial, so nothing runs beside it.
   - `spawn.go:109` (`SpawnStatusPush`) and `commit.go:149` read the seam unchanged.
   - Covered.
3. **`pushRecorder.record` now returns `Err`.**
   - Its only caller is `recordOrSpawnPush`.
   - The status-push test reads `Err` through `SpawnPairPush` (`spawn_status_integration_test.go`, around line 85).
   - Covered.
4. **Serial-rationale comments for the push seam.**
   - The diff removed or rewrote every `// Serial:` comment that named the push seam, including the file header in `reconcile_migrates_markers_integration_test.go`.
   - A grep found no comment left that names the seam as a reason to stay serial.
   - `teardownlock_integration_test.go:80-81` still names its package-level hooks. That remains true, as `SetRemoveAfterLockHookForTest` shows.
   - Covered.
5. **Docs and rule documents.**
   - No `.md` file names `SwapPushRecorderForTest` or `spawnDetachedPushFn` (grep over the repository, `_lym`/`.lym` excluded).
   - Under `PATTERN-test-speed`'s "Tests run in parallel" rule, the newly parallel tests comply, and the serial teardown test names its state.
   - Under `PATTERN-test-only-code`, the registry, `init`, `recordOrSpawnPush` and `pushRecorderFor` all sit in `export_test.go`.
   - Covered.
6. **Commit messages and trailers.**
   - Neither commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer.
   - Neither message claims a speedup with figures, so the agreement-claim rule has nothing to check.
   - Covered.
7. **`anchorMoverTemplate` and `commitAnchorTargets`.**
   - Readers: the `TestAnchorChange` rows that now call `newMoverHub`.
   - `newAnchorHub` stays for the no-op row (line 342), the integration rows and the helper at line 912, all of which fork their pairs after re-anchoring.
   - Calling `AddPair` inside a `Registration` build has precedent: `internal/loomcli/projectrecord_integration_test.go:36` and `internal/battencli/beamguard_integration_test.go:31`.
   - Covered.
8. **No `PATTERN.md` changes are declared, so none need to land.**

**Findings**

- **LOW, class `design`, at `internal/fabricengine/export_test.go` (`pushRecorderFor`, around diff lines 428-445).**
  - The "spawns no push" assertions used to catch any push the process made. A recorder now catches only a push whose request names a non-empty path under the registered root.
  - So a stray push naming paths outside the root, or a request with both paths empty, now falls through to `SpawnDetachedPush`. In a test binary that call returns `ErrSpawnUnderTest`, or nil for an empty request. Either way the push goes unrecorded, and the negative assertions pass without seeing it.
  - Affected assertions:
    - `commit_integration_test.go`, `UnresolvablePrimeFailsBeforeCommitting`: "want none"
    - `commit_partial_integration_test.go`, around line 110 (`TestCommit_PartialFailure_WarpCommitFails`): "want 0"
    - `teardownlock_integration_test.go:214` and `:233`: "want none"
  - The old recorder appended every request whatever its paths (old `swapPushRecorder` in the diff, lines 463-468). The new loop skips empty paths (`if path == "" { continue }`) and returns nil when no root matches.

Tool calls:
1. A grep over the repository for docs and code naming the push seam, plus a read of the teardown test's header comment. My context did not show whether any doc outside the diff, or the teardown test's serial comment, still named the seam.
2. A grep of the test files for leftover serial comments tied to pushes. My context did not show whether any comment outside the diff still gave the push seam as the reason to stay serial.
