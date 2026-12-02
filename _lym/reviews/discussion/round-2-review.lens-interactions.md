```yaml
lens: interactions
outcome: reported
```

Task: interactions lens. I checked each pair of the record's decisions that act on the same state, then checked the acceptance criteria and constraints against those decisions.

**Pairs checked**
- D2 pass at the head of `ReconcileHubWideAt` × Constraint "new modules' hub base files" (seed runs in each module's own turn): held. The pass creates `jacquard.yaml`/`motif.yaml`, and the seed at `configsync.go:515-530` then reads it as present.
- D2 creating the hub `jacquard.yaml` × D3 rewriting the hub `tapestry.yaml` to a stub "only once written": held, including the new-wins drop.
- D2 on clone/`lym fabric reconcile` (no SeedDefaults) × D3 stub: held. D2 now creates the target file at every site.
- D2 leaf-by-leaf move × D1 `motif` in-module table nesting flat names: held. Flat names keep their flat name through the pass and are nested in `motif`'s own turn, and `MoveKeys` drops a flat name whose nested path is set.
- D2 scalar `loom.discussion` → `motif.discussion.model` × D1 dropping the bare `discussion` entry from `loom`'s table: held.
- D3 emptied hub `loom.yaml` → header-only base × `loom`'s own turn in `ReconcileHubWideAt` (default branch, nothing left to prune): held.
- D3 snapshot/restore × D2's created files: held. Hub-side `snapshotConfig(boardDir)` lists the config dir and covers registered `jacquard`/`motif` paths. The worktree `tapestry.local.yaml` lives under `ScratchDir` (`layers.go:117`), which the listing doesn't cover, and D3 adds it explicitly.
- D2 reporting results × walk commit lists (`walk.go:267-276`, `394-404`): held as stated.
- D3 operator `--layer default --apply` stub removal × `snapshotBoardConfig` restore: held. It covers every file in the config dir.
- D3 stub removal × D2 "a second reconcile over the result changes nothing": wording conflict, filed as F-c.
- D4 in-memory move on reads (`checkProfiles`, battencli seed) × D5 refusal in `PrepareRunSettings` and `validateRunSettings`: held. The read paths move before calling `PrepareRunSettings`, `LayerRunSettings` included.
- D4 read tolerance of older-build writes × D5 refusal on a `lym config profiles` set: scope unstated, filed as F-b.
- D4 block move in `ReconcileHubWideAt`'s profiles turn (`moveBlocks`, template base moved too) × `ReinterpretJacquardBlocks`, which runs later in the walk: held. D4 leaves `motif` out in either order.
- D4 `carryMovedRunSettings` × D2 leaf rule (new wins): held.
- D5 load warning on a stray old path × D2/D5 list of reconciles: held. The walk runs only on a stamp change, and D5 lists the binary-change walk, not every verb.
- D5 refusing old names at the local layer × D4 seed writing local files from moved settings: held.
- Added entry "Land config-version-skew first" × Open risks bullet: broken, filed as F-a.
- Added entry × Constraints skew bullet: held. It still describes builds older than T7.
- AC1 against D1–D4: held (hub `loom.yaml` header-only, `motif.discussion.model: opus`, flat names nested, stub, no `motif` in a `jacquard` block).
- AC2 (`lym config reconcile --apply` in place of the walk) against D2/D5: held.
- AC3 (tier0 `configsync` row with SeedDefaults off) against D2/D3: held.
- AC4 (`configreg` broad test) against D4/D5: held. The refusal goes through `PrepareRunSettings` and the tolerance through `checkProfiles`, on different entry points.
- AC5 (battencli seed row) against D4: held.
- AC6 (loomengine warn/refuse rows) against D5: held.
- Constraint "PATTERN-config-layers" (file moves only in `configsync` and the walk) against D3's stub removal in `configcli`: held. A removal isn't a move, and `PATTERN-config-layers` (`pattern/PATTERN-config-layers.md:7`) already names the operator's reconcile as a remover.
- Constraint "PATTERN-tolerant-records" against D4/D5: held.

**Findings**

- **F-a**: LOW, consistency, `_lym/discussion/decision-record.md#Open risks`
  - Summary: the Open risks bullet still hands "whether this task's build waits for it, or the reverse" to the parent as an open call. The `### Added after Discussion (parent, 2026-12-02): Land config-version-skew first` entry already settles it.
  - Rubric: a writer's Open risks line that such an answer settles is a `consistency` finding whose fix drops the line.
  - Fix: drop the bullet, or reduce it to the overlap with T7 with no ordering question.
  - Evidence: `decision-record.md:175-179` and `:210-211`.

- **F-b**: LOW, design, `_lym/discussion/decision-record.md#D4`
  - Summary: D4 says a `lym config profiles` set refuses an old cross-module name "in a profile block" before `CheckLoad`. It doesn't say whether that judges only the block being set or the whole stored file.
  - Why it matters: D4 promises that "an entry or profile an older build wrote after the walk still starts its run". If the refusal scans the whole file, any unrelated profiles set is refused once an older build has written an old name there, until a reconcile runs. That would undo the tolerance the same decision gives on reads.
  - Existing pattern: `setChecked` tolerates a pre-existing failure only by comparing before/after `CheckLoad` errors, and D4 puts this refusal outside `CheckLoad`.
  - Fix: state that the set refuses an old name only in the value it writes, or apply the same before/after comparison.
  - Evidence: `decision-record.md:127-131`; `internal/configcli/configcli.go:293-316`.

- **F-c**: NIT, consistency, `_lym/discussion/decision-record.md#D2`
  - Summary: D2 says "A second reconcile over the result changes nothing". D3 makes the operator's `lym config reconcile --layer default --apply`, itself a reconcile, remove the hub `tapestry.yaml` stub on its next run.
  - Fix: scope the idempotence claim to the pass, or except the stub removal.
  - Evidence: `decision-record.md:88` and `:101-103`.

Tool calls: none. Throwaway repositories created: none.
