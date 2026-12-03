```yaml
lens: fix-code-correctness
outcome: reported
```

Lens: fix-code-correctness. I found one LOW issue and no other findings.

**LOW: four added comment lines run over the 120-character limit.**
- Lines: `internal/battenshed/seamchild_test.go` ("The named modules are written, and a module an earlier Call wrote…", 127 characters), `internal/driftengine/judgesnapshot.go` ("It writes the copies on every ask write, and reads them back…", 124), `internal/hubreconcile/doc.go` ("A worktree's step that fails after its reconcile returned…", 124) and `internal/hubreconcile/walk.go` ("A failure after the reconcile returned restores the files…", 134).
- Evidence: the awk length check in my call below, run over the comment lines this fix added.
- Fix: split each line at a clause boundary.

I traced each changed branch with a concrete input and found no wrong result.
- **F1, `writeRunSettings`:**
  - First call with no record: `earlier` is nil and `stale` is nil. `RemoveLocalOverrides` is still called with an empty list, which the new test stub tolerates.
  - Interrupted call, then a call whose settings name `darn`: the pre-write record holds `loom`, so `stale` is `[loom]` and the next call removes it.
  - `operator`, which was never in the record, is kept.
  - Failure paths: a failure before the pre-write record, such as an unreadable board or invalid settings, leaves the old record intact. An undecodable record is treated as naming no module, so nothing is removed on its word.
  - Callers: the only user of the changed `RemoveLocalOverrides` signature in `wire.go` and the test stubs is `seamchild.go`.
  - Test: the red-check already shows the subtest fails with the pre-write record broken (leftover `loom`).
- **F2, `reconcileWorktree`:**
  - `written` is built from the applied results' files, and the beam file is added when values were renamed or the rename failed.
  - `ownWrites` restores a file only if it is in `prior` and its disk bytes still equal what the walk left. It also handles a file the walk removed (written is nil).
  - The `ReconcileAll` error path keeps the whole-snapshot restore, which `ensure_crossmodule_integration_test.go` lines 223–227 pin.
  - The merge-in-progress and commit-failure paths use `written`, and `TestEnsure_FailedPairCommitKeepsAConfigFileWrittenBesideTheWalk` still holds: `beam.local.yaml` was never written by the walk, and `loom.yaml` was.
  - Residual: a narrow window between the reconcile's write and the `snapshotFile` read, which treats an external write there as the walk's. No test covers a failure after the reconcile with an external write beside it, but the rubric does not require one.
- **F4, `frontDecision`:**
  - For a plain worktree of a hub's repository, `resolveHub` returns not-in-hub, `ResolveWorktree` succeeds, and `hubOfRepository` finds the hub.
  - `location` becomes the hub's, `inHub` is true, and `plainRoot` is the plain worktree's root.
  - The pool, keep-warm config, records dir and call key now use the hub's location, which matches `loadGate`.
  - `treeIdentity` uses `plainRoot` and `registerRunner` skips it; those are the only uses of `call.location` I found.
  - The inherited-slot check now runs for this case.
- **F3 and F6:** comment-only changes; nothing to run.

Throwaway repositories created: none.

Tool calls:
1. Ran the awk length check on the comment lines added since `82d71e8c5`, because my context had no measured line lengths.
