```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I attacked the record's claims and bounds and built counterexamples where they break.

**Claims attacked**
- D2: the pass at the head of every `ReconcileAll` and `ReconcileHubWideAt` call means no prune sees a moved key. **Held under Apply, broken on a dry run** (F-BB2).
- D2: the pass creates an absent target file at every site, clone and `lym fabric reconcile` included. **Held.**
- Constraints: clone and `lym fabric reconcile` seed no hub file for `jacquard` or `motif`, so the pass's file is the only one they write. **Held.** When nothing moves, `repoDefaultAbsent` (`walk.go:96-106`) keeps the stamp stale, so the next verb's walk seeds the file.
- D2: "a second reconcile over the result changes nothing". **Held** for the stub and for emptied files.
- D2: leaf-by-leaf move, the new leaf winning. **Held as stated.** Edge case: an empty-mapping area has no leaves, so nothing moves and the old file is never emptied (F-BB5).
- D3: "a worktree or local file is a sparse upper layer, and its absence fails no load of either build". **Broken for a standalone checkout** (F-BB4).
- D3: a walk that fails after the pass restores every file. **Held.** `snapshotConfig` covers the config dir and registered modules' files; D3 adds `tapestry.local.yaml`. `reconcileDefaultLayer` restores through `snapshotBoardConfig`.
- D3: the worktree removal reaches the reconcile commit. **Held.** A missing path stages its deletion (`bolt.go:49`; `walk.go:394-404` precedent).
- Goal: every place reaches the new name "with no operator step". **Broken for in-flight pairs** (F-BB1).
- D4: every settings-block read moves old names in memory; the readers are `checkProfiles` and the seed. **Held.** The other direct `run_settings` readers (`dobbyengine/tasksetting.go:250`, `boardengine/store.go:322`, `boardengine/task.go:416`) read only `beam` or check projects.
- D4: `PrepareRunSettings` refuses, so the board write refuses; the profiles set refuses before `CheckLoad`. **Held as designed.** `setChecked` (`configcli.go:293-306`) needs the extra refusal D4 names, since `checkProfiles` would pass after the in-memory move.
- D5: a default or worktree file layer warns on a stray old path, naming the reconcile. **Broken for `tapestry` files** (F-BB3).
- D5 Bound: every call of `ReconcileAll` and `ReconcileHubWideAt` runs the pass, and nothing else moves the value. **Held.**
- Constraints: an older build refuses a settings block naming `jacquard` or `motif`. **Held**; the "Land config-version-skew first" added entry settles it.

**Findings**

- **F-BB1 — MEDIUM (raise if the handler judges it blocks landing), class design, `_lym/discussion/decision-record.md#D2`/`#D3`**
  - Summary: the pass moves each worktree independently, so the move turns a diverged config file into a merge conflict at merge-in or landing. The record is silent on this, and the git behaviour it rests on is unpinned.
  - Counterexample:
    - A pair branched from main tuned its tracked `tapestry.yaml` (`implementer: weaver` plus `plan.max_bounces: 3`); main left its copy as it was.
    - The walk commits on each side a deletion of `tapestry.yaml` and a newly created `jacquard.yaml` with different bytes.
    - Merging main into the pair gives `CONFLICT (rename/delete)` plus `CONFLICT (add/add): Merge conflict in jacquard.yaml`. Without the move, the same merge is trivially clean: only one side changed the file.
    - The same shape hits `motif.yaml` wherever a pair's `discussion:` values differ from its parent's.
  - Evidence:
    - `git merge-tree --write-tree` in a throwaway repo, case 1: `tapestry.yaml` holding `implementer: weaver`; pair tunes and moves, main moves only. Output quoted above.
    - Per-worktree commits: `internal/hubreconcile/walk.go:346-447`.
  - Fix: state how a pair's merge of its parent, and Finalize's landing, meet independently created `jacquard.yaml`/`motif.yaml`, and pin the git result. For example, have the pass keep git's rename detection by writing the new file from the old file's bytes, or state the conflict and its way forward.

- **F-BB2 — LOW, class design, `_lym/discussion/decision-record.md#D2`**
  - Summary: on a dry run the pass writes nothing, and each module's turn re-reads its file from disk. So `lym config reconcile` without `--apply`, under `PruneUnknown`, reports `loom.discussion.*` as removed keys rather than moved.
  - Counterexample: a worktree `loom.yaml` with a `discussion:` block, then `lym config reconcile` (dry run). `loom`'s turn reads the unmoved file and prunes the block as unknown in its report.
  - Evidence:
    - Each turn reads `os.ReadFile(cfgPath)` (`configsync.go:510`, and `reconcileSparseFile` at 355-366).
    - Dry run: `configcli.go:596` (`Apply: apply, PruneUnknown: true`); `hubwide.go:202-203`.
  - Fix: say that on a dry run the pass hands its moved documents to the module turns in memory, or that the dry-run report shows the move rather than a prune.

- **F-BB3 — LOW, class design, `_lym/discussion/decision-record.md#D5`**
  - Summary: once `tapestry` is unregistered, no load reads a `tapestry.yaml` or `tapestry.local.yaml`. A value an older build writes there after the walk gets no warning or refusal. It is silently ignored until a reconcile runs, and the walk runs only on a binary change.
  - Counterexample: an older build's `lym config tapestry --set plan.max_bounces=5 --layer default` writes into the hub stub. The new build reads `jacquard` defaults and warns of nothing.
  - Evidence:
    - The walk runs only on a stale stamp: `walk.go:48-52`.
    - D5 promises a warning "naming the command for its layer".
  - Fix: state that a stray value in an old module's file is not warned of, or add a warning for a non-empty retired-module file.

- **F-BB4 — LOW, class design, `_lym/discussion/decision-record.md#D3`**
  - Summary: D3's rationale says a worktree file's absence fails no load of either build. In a checkout with no board dir, though, the worktree `tapestry.yaml` is the base layer. D3 removes it once emptied, unlike `loom.yaml`, which it keeps as a header-only base there, so an older build's strict tapestry load fails on the absent base.
  - Evidence:
    - Standalone base: `configsync.go:213` ("Standalone (boardDir empty), the worktree file is the base layer").
    - PATTERN Strictness: "Strictness applies to the base layer … else the worktree file", and `Load` "differ only on an absent base-layer … file" (`pattern/PATTERN-config-layers.md`).
  - Fix: treat a standalone `tapestry.yaml` as D3 treats a standalone `loom.yaml` (header-only stub), or scope the rationale to hubs.

- **F-BB5 — LOW, class design, `_lym/discussion/decision-record.md#D2`**
  - Summary: the area entry expands only "to the leaves the old file holds". An area holding an empty mapping (`discussion: {}`, or `advisors: {}` under it) has no leaf, so nothing moves and the old key stays. The file is never emptied, so it is neither removed nor stubbed.
    - Hub and worktree layers then warn on every load, since the walk does not prune.
    - The local layer refuses on every load, since a local file is pruned on any reconcile but the pass runs first and leaves it; the prune would remove it only if it treats the key as unknown.
  - Evidence:
    - The walk does not prune: `configsync.go:624-627`.
    - Open maps under `discussion`: `loomengine/config.go:639-650`.
  - Fix: state that an old area left with no leaf is removed by the pass.

**Tool calls**
1. `walk.go:44-110` (`ensure`, `repoDefaultAbsent`) and a grep for direct `run_settings` readers and `"tapestry","implementer"` lookups: the manifest held neither the walk trigger nor the other readers.
2. `boardengine/task.go:395-440`: to see what the `t.RunSettings[module]` read at line 416 does.
3. The first attempt at the git merge check, building files by redirect. The shell guard refused it, so nothing ran.
4. Git merge behaviour of independently moved files, via plumbing in the throwaway bare repo `.scratch/gitcheck-bound-breaker`: no context held git's add/add and rename behaviour.
5. Removing that repo.

Throwaway repo created and removed: `.scratch/gitcheck-bound-breaker`.
