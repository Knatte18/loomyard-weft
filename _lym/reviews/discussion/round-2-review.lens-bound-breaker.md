```yaml
lens: bound-breaker
outcome: reported
```

I attacked each claim and bound in the decision record against the code I had read; 14 held and 3 broke, all at LOW.

**Claims attacked:**
- **Held.** D2: the pass reaches every reconcile, including clone (`clone.go:73` and `:122`), `lym fabric reconcile` (`fabric.go:705`), the single-pair reconcile and both forms of `lym config reconcile`.
- **Held.** D2: with the pass at the head of the call, no prune of `loom` or of a local file sees the old key first. This depends only on the order the record states.
- **Held.** D2: a leaf-by-leaf move drops an old leaf only where the new leaf is set. The record expands before `MoveKeys` (`move.go:93-99`). The open maps that could be partly merged are tapestry's per-round lists (`tapestry.go:143`), which are leaves.
- **Held.** D2: the pass's results reach the walk's commits. A removed worktree file already reaches `f.Commit` today, through `reconcileSparseFile`'s removal (`configsync.go:383-386`).
- **Held.** D3: the hub stub is written only after `jacquard.yaml` holds the values, within one `ReconcileHubWideAt`.
- **Held.** D3: the hub `loom.yaml` emptied by the pass becomes the header-only base (`configsync.go:658`). An emptied worktree or local file is removed (`configsync.go:383`).
- **Held.** D3: snapshot and restore. The hub `tapestry.yaml` sits in the config dir that `snapshotConfig` lists (`walk.go:585-600`). `tapestry.local.yaml` sits under `ScratchDir` (`layers.go:117`), which the record adds explicitly. `snapshotBoardConfig` covers the whole board config dir (`hubwide.go:259-285`).
- **Broken.** D3: "Only the operator's `--layer default --apply` removes the hub stub", together with the rationale about an older build's strict load. See finding 3.
- **Held.** D4: the board's `run_settings` write refuses an old name. `validateRunSettings` is the one write path (`boardcli/runsettings.go:54`, `:223`).
- **Held.** D4: the seed moves old names in memory. `LayerRunSettings` calls `PrepareRunSettings` on both the profile and the settings (`runsettings.go:143`, `:147`), so `battencli` must move both first, which D4 states.
- **Held.** D4: `ReinterpretJacquardBlocks` works in either order. In the walk, `moveBlocks` runs inside `ReconcileHubWideAt` before `applyReinterpretations` (`walk.go:261`, `:277`).
- **Held.** D4/D5: a `lym config profiles` set refuses an old name before `CheckLoad` (`setChecked`, `configcli.go:293-306`).
- **Broken.** D5: "Every place a person or agent writes a key refuses an old name". See finding 2.
- **Broken.** D5: "A load that meets an old path in a file layer … warns once". See finding 1.
- **Held.** D5 Bound: a value an older build wrote halts no run.
- **Held.** Constraints: the seed runs inside each module's own turn, after the pass (`configsync.go:515-530`).
- **Held.** Constraints (skew): an older build refuses a block naming `jacquard` or `motif` (`runsettings.go:55-57`). The added entry "Land config-version-skew first" settles the ordering.

**Findings:**

1. **LOW · design · `_lym/discussion/decision-record.md#D5`**
   - Summary: D5's warning covers only an old path inside a registered module's file. A value an older build writes into the hub `tapestry.yaml` stub, or into a worktree `tapestry.yaml`, is never read and never warned of, because no registered module loads that file.
   - Counterexample: an older build runs `lym config tapestry --set implementer=x`. The new build ignores the value silently, with no way forward. The walk does not move it until the next binary change, because the stamp is current (`walk.go:49`).
   - Evidence:
     - `support-log.md:10` ("a file of an unregistered module is never read").
     - `configreg.Modules()` iteration in `ReconcileAll` and `ReconcileHubWideAt` (`configsync.go:227`, `:506`).
     - `walk.go:44-52`.

2. **LOW · design · `_lym/discussion/decision-record.md#D4`**
   - Summary: an editor edit of `profiles.yaml` lets an old cross-module name in.
   - Cause: `copyStagedToHub` checks an edit through `checkHubModule`, which runs the profiles module's `CheckLoad`. Under D4 that is `checkProfiles`, which moves old names in memory and so passes them. D4 and D5 add the refusal only on the `--set` path (`setChecked`).
   - Counterexample: the operator writes `tapestry: {loom: {discussion: …}}` in the editor that `lym config profiles` opens. The edit is accepted and stays until the next binary change's walk, which breaks D5's "every place a person or agent writes a key refuses".
   - Evidence: `internal/configcli/hubwide.go:501-532`, `internal/configreg/configreg.go:174`, `internal/configcli/configcli.go:293-306`.

3. **LOW · design · `_lym/discussion/decision-record.md#D3`**
   - Summary: removing the stub is not final while an older build runs, and D3 sets no bound on when the operator may remove it.
   - Counterexample: D5's own default-layer warning sends the operator to `lym config reconcile --layer default --apply`, which removes the hub `tapestry.yaml` stub. The older build's next verb then finds its per-worktree default absent: `repoDefaultAbsent` marks the stamp stale. Its walk reseeds `tapestry.yaml` as the header-only base and commits it to the board. The removal is undone, and the hub file flips between the two builds.
   - Any older-build load that runs before that walk fails on the absent base, which is the failure the stub exists to prevent.
   - Evidence: `internal/hubreconcile/walk.go:49`, `:93-106`, `:261`; `internal/configsync/configsync.go:515-530`; `decision-record.md` D3 lines 101-103 and D5 line 145.

No throwaway repositories created.

Tool calls:
1. grep for `OpenMaps`, `WholeEntries` and `PerNameMaps` in the `loomengine` and `configreg` specs, the `CheckLoad` and `errHubFileLoad` sites in `hubwide.go`, and the `validateRunSettings` callers in `boardcli`: the manifest lacked the open-map shape behind the leaf expansion, the editor write path and the other `run_settings` writers.
2. `tapestry.go:140-150` and `hubwide.go:495-532`: to read the open-map list and the editor edit's check, which the manifest did not cover.
