```yaml
lens: walkthrough
outcome: reported
```

Lens: walkthrough. I ran one concrete case per decision through the cited code. No mechanism breaks on the cases the record names. One mixed-shape edge case outside them makes the pass fail the whole reconcile.

**List: each decision, the case used, purpose met or not**

- **D1**, worktree `loom.yaml` holding `discussion_max_bounces: 3`: **met.**
  The cross-module pass writes the flat name to `motif.yaml`. `ReconcileAll`'s module loop then reaches `motif`, whose own table nests it to `discussion.max_bounces`, and `loom`'s turn has nothing left to prune.
- **D2, walk**, hub `tapestry.yaml` with `plan.max_bounces: 2` and no hub `jacquard.yaml`: **met.**
  - The pass creates `jacquard.yaml` as header plus unit and stubs `tapestry.yaml`.
  - `jacquard`'s own turn reads the file fresh (`configsync.go:509`), takes the `default` branch and changes nothing, so its own Result is not Applied.
  - The commit therefore depends on the pass's own Result, which D2 requires.
- **D2, clone and `lym fabric reconcile`**, the same hub, `SeedDefaults` off: **met.**
  The pass creates the file, so the skip at `configsync.go:515` is not reached. The clone commits the whole repo, and fabric reconcile commits `ChangedFilesRel` of the pass's results.
- **D2, leaf-level moves**, the acceptance fixture (hub `motif.yaml` with `reviewer_fan`, hub `loom.yaml` with `reviewer_fan` and `max_bounces`): **met.**
  `reviewer_fan` is dropped and `max_bounces` moved. `removeKey` drops emptied parents (`layers.go:498-502`), so no `discussion: {}` stub is left behind.
- **D2, leaf-level moves, mixed shapes** (old leaf under an area where the new file holds a scalar on an ancestor of that path): **not met.**
  See finding 1.
- **D2, worktree**, a scalar `discussion: opus` plus a flat `discussion_max_bounces`: **met.**
  The scalar goes to `motif.discussion.model` and the flat name keeps its name. `motif`'s turn nests it under the existing `discussion` mapping, and the worktree commit carries it through `ConfigFileRel("motif")`.
- **D2, `reconcileDefaultLayer`**: **met.**
  Its dry-run pre-call (`hubwide.go:222`) writes nothing, its snapshot is taken next, and the apply call then runs the pass.
- **D3, hub `loom.yaml` holding only `discussion:`**: **met.**
  The pass empties it to the header-only base. `loom`'s own turn finds a present header-only file and changes nothing.
- **D3, stub**: **met.**
  A second walk finds no key in the stub, and an older build's walk prunes nothing from it.
- **D3, failure restore**: **met.**
  - Hub: `snapshotConfig(boardDir)` covers `tapestry.yaml` through `ReadDir`, and the new `jacquard` and `motif` paths as absent, so restore removes them.
  - Worktree: `tapestry.local.yaml` lives under `.lym/config` (`layers.go:117`), which the snapshot does not cover; D3 adds it.
- **D3, worktree `tapestry.yaml` removal**: **met.**
  The commit list takes `ConfigFileRel("tapestry")` from an Applied worktree-layer Result. `ReconcileAll` already deletes and commits emptied sparse files, so the path exists.
- **D3, stub removal by `lym config reconcile --layer default --apply`**: **met.**
  The stub is in `snapshotBoardConfig`'s `ReadDir`, and `CommitWritten` stages a deleted path that HEAD holds (`bolt.go:49`).
- **D4, `run_settings`** `{tapestry:{implementer:weaver}, loom:{discussion:{max_bounces:3}}}`: **met.**
  `MoveSettings` runs the cross-module table first, and `removeKey` drops the emptied `loom`, so `PrepareRunSettings` sees no `loom: {discussion: {}}` to refuse.
- **D4, profiles**: **met.**
  - The block move runs in `ReconcileHubWideAt` before `applyReinterpretations` (`walk.go:261,279`), and D4 makes `ReinterpretJacquardBlocks` leave `motif` out in either order.
  - `FollowTemplate` compares the in-memory moved base with the new template at the new paths.
- **D4, seed**: **met.**
  `battencli`'s `prepareRunSettings` moves both the profile block and the entry in memory before `LayerRunSettings`, whose `PrepareRunSettings` calls still refuse an old name.
  `setChecked`'s CheckLoad comparison (`configcli.go:298-305`) would pass an old name that `checkProfiles` moves in memory, so the profiles set's own refusal, which D4 states, is needed.
- **D5, an older build's `discussion:` block in worktree `loom.yaml`**: **met.**
  The load warns, and `lym config reconcile --apply` runs `ReconcileAll` with the pass at its head and moves it.
- **Constraints, seed order**: **met.**
  The pass runs before the loop, and the seed's `fileAbsent` is read inside each module's turn, so the seed finds the file the pass made.
  A prime-seeded hub `loom.yaml` drops its `discussion` block in `sparseSeed`'s prune (`configsync.go:416`). The prime's own worktree reconcile still moves it, so no value is lost beyond what today's seed shares.
- **D6, D7**: prose and reader renames, with no mechanism to run.

**Findings**

1. **LOW, design, `_lym/discussion/decision-record.md#D2`**
   - Summary: the leaf-by-leaf rule handles only an old leaf whose exact new path is set. An old leaf whose new path has a scalar ancestor in the new module's file falls through to the move, and `MoveKeys` then errors.
     Example: an older build writes `loom.discussion.reviewer_model.<name>` (an open map, `config.go:642`) after the new build set a scalar `motif.discussion.reviewer_model`. The move then fails with "a non-mapping value on a new path", and so does every later walk and reconcile.
   - Fix: D2 states what the pass does when an ancestor of the new leaf path holds a non-mapping: drop the old leaf as "new set".
   - Evidence: `internal/yamlengine/move.go:97,106-108` (`findValueNode` on the exact path, then the `parentMappingOf` error); `internal/loomengine/config.go:639-650`.
   - Origin: this is not on a changed hunk at BLOCKING, so it can only be carried as a note.

Tool calls:
- Read `removeKey` in `internal/yamlengine/layers.go`: to check whether an emptied parent mapping is dropped after a leaf move. My context had `MoveKeys` but not its helper.
- Read `sparseSeed` in `internal/configsync/configsync.go`: to check whether a prime seed keeps the `discussion` block the template lacks. My context showed only its call sites.

No throwaway repositories were created.
