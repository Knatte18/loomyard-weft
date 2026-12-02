```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged each proposal the fixer applied as written (F1, F2, F3, F5, F6, F7) and found no case where one breaks.

No findings.

- **F1** (runprofile names `loomengine.MotifModule`): there is no import cycle, test builds included. `go list -test -deps ./internal/loomengine` lists neither `internal/runprofile` nor `internal/configreg`, and no loomengine test file imports them.
- **F3** (broken pair `weaver.yaml`): in `reconcileWorktree` (`internal/hubreconcile/walk.go:398-402`), `snapshotConfig` runs and then `ReconcileAll`, with no module load between them. So the walk fails only in weaver's own turn, after the cross pass and jacquard's local turn. The restore is therefore exercised, not passed vacuously.
- **F6** (`pendingFiles`):
  - Every module-file read in configsync is a single `os.ReadFile` (lines 288, 356, 509). The card routes all three through `pendingFiles`.
  - The remaining reads touch no file the pass rewrites in the same call: `readTemplateBase` (119), `primeConfig` (460) and `templateUnderBase`, which only reads the hub base inside `ReconcileAll`.
  - No path is read twice in one call, so no stale pending bytes can be read after a module's own write.
  - Each new dry-run assertion fails when the pass's bytes are not used: the forced local prune would report `discussion.timeout_min` as removed.
- **F7** (prose moved to Card 5):
  - In Card 5's stencils, the old key names appear only inside HTML comments.
  - Every test that names those stencils and holds an old key is already one of Card 4's targets: `partsMaxSetting`, `TestDiscussionWriteEntry_GateConfig`, `planSplitSetting`, `TestPlanSplitRows` and `partsTableConfig`.
  - Splitting the prose out therefore leaves Card 4's tier0 gate intact.
- **F2 and F5**: neither proposal conflicts with any other text in the plan.

I created no throwaway repository.

Tool calls:
1. Ran `grep` over loomengine's test imports and `go list -test -deps ./internal/loomengine`. My context checked only the non-test dependency set for an F1 cycle.
2. Grepped for tests that name Card 5's prose files, to see whether splitting out F7's prose breaks a gate. My context lacked those tests.
3. Grepped Card 5's stencils and the matching tests for old key names, to see whether a test reads old keys from stencil prose. My context lacked both.
4. Grepped `reconcileWorktree` in `internal/hubreconcile/walk.go` for the read order before `ReconcileAll`, which F3's proposal depends on. My context lacked it.
5. Grepped every file read in `internal/configsync/configsync.go`, to check that F6's routing covers them all and no read is stale. My context lacked the full list.
