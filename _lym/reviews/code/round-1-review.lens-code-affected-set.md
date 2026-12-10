```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff forces outside the lines it touches, and whether each such member was updated.

**Per change: the affected set, covered or not**

1. **`websterengine.Git` gains `AddedPaths`.**
   - `realGit` and `fakeGit` (`gitfake_test.go:346`): covered.
   - weaverengine's `fakeGit` (`run_fixture_test.go:63`) and weavercli's `stubGit` (`reset_test.go:25`) embed the interface. Neither reaches `RecordBatch`, so neither calls `AddedPaths`: covered.
   - Real-git fixtures (`newRecordFixtureOver`, `newRecoverFixtureOver`) take `realGit`: covered.
2. **The `record-batch` secret-file failure and its way forward** (reset to batch-start, delete the files, recover-batch).
   - `record-batch` help text (`recordbatch.go`) and websterengine `doc.go`: covered.
   - The Master stencil `contracts/stencils/webster/webster-template-master.md`, `batch_failed` rung at :177: **not covered** (F1).
3. **The new `fabric.yaml` key `secret_paths`.**
   - Template, `ConfigSpec` classification, `TestConfigTemplate`, the local-layer refusal table in `config_test.go`, fabricengine `doc.go`, `fabriccli` commit help: covered.
   - Outside `internal/fabricengine`, no doc lists fabric.yaml's keys (searched on `warp_exclude`): nothing else to update.
4. **The `Fabric.Commit` refusal.**
   - `Commit` doc, `commit.go` header, `PATTERN-fabric-boundary.md`, fabric commit help: covered.
   - The push and sync help texts carry no refusal wording for `.lym` either, so there is no precedent to follow: no finding.
5. **The new leaf package `internal/secretpath`.**
   - `PATTERN-leaf-packages.md` section, `leaf_enforcement_test.go`, `testmain_test.go` (test-isolation): covered.
   - No central registry of leaf packages exists in `cmd/` or `testkit` (searched on fswatch): nothing else to update.
6. **New `gitrepo` CLI method `NewPathsIn`.**
   - `cmd/lym/gitrepoboundary_test.go` pinned list: covered.
   - `AddedFilesBetween` goes through `readGoGit`, so it needs no pin.
7. **Commit messages and departures.** The range is one commit ("Bench input: sensitive-path-commit-guard round-1 code") with no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers. Nothing to judge.
8. **Declared PATTERN changes.** The directive declares none: no finding.

**Findings**

- **F1**
  - Severity: BLOCKING
  - Class: design
  - Location: `contracts/stencils/webster/webster-template-master.md:177`, not changed by the diff; the failure is raised at `internal/websterengine/recordbatch.go`, `failOnSecretPaths`.
  - Summary: the Master stencil's `record-batch` → `{"batch_failed": true}` rung tells Master to run `lym webster recover-batch <NN>` straight away. Its only exception (:178) is a way forward naming a plan edit. So the unattended driver never runs the new failure's `lym webster reset --to batch-start --batch NN` step. The recovery then builds on a branch whose history still holds the secret file, and the push carries it outward. That defeats the guard the Goal asks for on the path where record-batch actually runs.
  - Fix direction: add a rung for the secret-file failure that runs its reset step before recover-batch. Alternatively, have webster itself perform the reset inside the failure.
  - Evidence: `webster-template-master.md:177-178`; the diff's `recordbatch.go` hunk at +616 (`failOnSecretPaths` way-forward steps).

No other affected-set member is left wrong.

**Throwaway repositories:** I created none.

**Tool calls**

1. A grep for `warp_exclude` across docs, leaf registries, `record-batch` specs and stencils, and `websterengine.Git` users: the manifest held none of these readers.
2. weaverengine's `fakeGit`, weaver's calls into `RecordBatch`, fabricengine `doc.go`'s key mentions, and the Master stencil's recover-batch lines: one hop beyond the manifest, to check the stubs and the stencil rung.
3. The Master stencil's `batch_failed`, `webster reset` and way-forward lines: needed to read the full failure ladder.
4. The fabriccli help texts for refusal wording: to check whether the push and sync help also needed the new refusal.
