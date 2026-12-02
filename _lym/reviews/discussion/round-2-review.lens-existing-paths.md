```yaml
lens: existing-paths
outcome: reported
```

Existing-paths lens: I traced every code path that already writes or reads the state D1–D7 change, and checked whether each decision's result survives it.

**Paths traced, per decision**

- D2, `hubreconcile` walk hub-wide turn (`walk.go:261`, `SeedDefaults` on): the pass at the head of the call creates hub `jacquard.yaml`/`motif.yaml`, and the seed in the module's own turn (`configsync.go:515-530`) finds them present. Survives.
- D2, clone hub-wide (`clone.go:73`) and `lym fabric reconcile` (`fabric.go:705`), `SeedDefaults` off: the pass creates the target file. Without a value to move, the file stays absent, `repoDefaultAbsent` (`walk.go:93-106`) marks the stamp stale and the next walk seeds it. Survives.
- D2, clone worktree reconcile (`clone.go:122-140`): it records `ConfigFile(WeftBase, r.Module)` for each applied worktree-layer result and commits those paths. A removed `tapestry.yaml` reported as `Module: tapestry` reaches the commit, the same route an emptied file's removal takes today. Survives.
- D2, single-pair reconcile at task create (`battencli/wire.go:1183`, `1244` → `reconcilePair`): it runs before Seed-Child, so a pair skipped as incomplete by the walk has its files moved before the seed. Survives.
- D2, `lym config reconcile --apply` (`configcli.go:596`), which has no restore: a failure in a module turn after the pass leaves the moved files in a consistent state. Survives.
- D2, walk hub commit (`walk.go:265-276`) and worktree commit (`walk.go:393-404`): these carry the pass's results as D2 states, provided the pass reports them as `Result`s. Survives.
- D2, prime seed of an absent hub `jacquard.yaml` (`primeConfig`, `configsync.go:524-528`): the hub-wide turn runs before the prime's worktree pass, so the prime still holds `tapestry.yaml` and the hub seed is header-only. The prime's own values move to its worktree `jacquard.yaml`. Survives, no value lost.
- D3, walk snapshot and restore (`walk.go:583-621`): the config-dir listing covers worktree `tapestry.yaml` and the hub stub. The new modules are registered. D3 adds `tapestry.local.yaml`. Survives.
- D3, `reconcileDefaultLayer` restore (`hubwide.go:221-235`, `259-286`): it covers every file in the board config dir. Survives.
- D3, older build's walk or `repoDefaultAbsent` after the stub is kept: it sees the stub present and does not re-seed. After the operator removes the stub, an older build re-seeds a header-only `tapestry.yaml`, which is harmless. Survives.
- D3/D7, Seed-Child local rewrite (`battenshed/seamchild.go:135-170`, `RemoveLocalOverrides` at `battencli/wire.go:1671-1690`): **breaks** (F-A below).
- D4, walk `carryMovedRunSettings` (`walk.go:450-471`) and profiles `moveBlocks` (`configsync.go:556-595`): `moveBlocks` takes only second-level `&lt;profile&gt;.&lt;recipe&gt;` prefixes, so a recipe block named `tapestry` is never taken for a module. `defaults.&lt;recipe&gt;` scalars are skipped. Survives.
- D4, `ReinterpretJacquardBlocks` (`reinterpret.go:118-171`), run in the same hub write after `ReconcileHubWideAt`: D4 covers both orders. Survives.
- D4, seed read (`battencli/runsettings.go:25-56` → `LayerRunSettings` → `PrepareRunSettings`): D4 names the in-memory move there. Survives as recorded.
- D4/D5, board write (`boardcli/runsettings.go:218-236`) refuses through `PrepareRunSettings`. Survives.
- D4/D5, `lym config profiles` set (`setChecked`, `configcli.go:293-307`): D4 adds an explicit refusal. Survives as recorded.
- D4/D5, `lym config profiles` editor save (`editHubWide` → `copyStagedToHub` → `checkHubModule` → `CheckLoad` = `checkProfiles`, `hubwide.go:446-530`, `386-391`): **breaks** (F-B below).
- D5, older build's `lym config tapestry` write into the hub stub after the walk: the value is ignored until the next pass. D2 and D5's bound state this. Survives.

**Findings**

- **F-A**: LOW, design, `_lym/discussion/decision-record.md#D3`.
  - Summary: Seed-Child's local rewrite leaves a stale `tapestry.local.yaml` in place, and the next reconcile's cross-module pass merges it into `jacquard.local.yaml`. That breaks the invariant that a pair's local layer equals its task's run settings, and the record says nothing of it.
  - Cause: `RemoveLocalOverrides` removes only registered modules' local files (`internal/battencli/wire.go:1671-1690`, `for _, module := range configreg.Names()`). Once `tapestry` is unregistered, Seed-Child (`internal/battenshed/seamchild.go:169`) no longer clears a `tapestry.local.yaml`.
  - How a stale file arises: an older build's seed writes one after the walk, during the skew window the added T7 entry narrows but does not remove. Any later `lym config reconcile --apply` or walk then moves its leaves into `jacquard.local.yaml` wherever that leaf is unset (D2's leaf rule). The task runs with values its `run_settings` do not hold.
  - Fix: in D3, state that Seed-Child's local rewrite also removes the old module's local file. Alternatively, state that the cross-module pass drops a stale old local file rather than merging it.
- **F-B**: LOW, design, `_lym/discussion/decision-record.md#D4`.
  - Summary: D5 says every place a person writes a key refuses an old name. D4 adds that refusal only to the `lym config profiles` set (`setChecked`).
  - Cause: the editor form of `lym config profiles` validates through `copyStagedToHub` → `checkHubModule` → `module.CheckLoad` (`internal/configcli/hubwide.go:386-391`, `503-530`). That check is `checkProfiles`, which D4 makes move old names in memory and pass.
  - Effect: an editor save that names module `tapestry` or `loom.discussion` in a recipe block is committed without refusal. Reads honour it in memory, so no value is lost, but D5's claim is false for this path.
  - Fix: in D4, name the editor path (`copyStagedToHub`) beside `setChecked` as refusing an old cross-module name. Alternatively, narrow D5's "every place" to the paths D4 names.
- **F-C**: LOW, consistency, `_lym/discussion/decision-record.md#D3`.
  - Summary: D3's rationale says a worktree file's absence fails no load of either build. That is false in a checkout with no board dir, where the worktree file is the strict base: `configsync.go:211-213` and `PATTERN-config-layers` "Strictness".
  - Effect: D3 keeps an emptied standalone `loom.yaml` as a header-only base, but removes an emptied standalone `tapestry.yaml`. An older build's strict `tapestry` load there then meets an absent base.
  - Fix: give a standalone worktree `tapestry.yaml` the same header-only treatment D3 gives a standalone `loom.yaml`, or scope the rationale sentence to a hub.

**Tool calls**

1. grep for `RemoveLocalOverrides`, pair-reconcile callers and `errHubFileLoad`: the manifest lacked Seed-Child's local removal, `Ensure`'s pair caller and the hub editor's check.
2. `wire.go:335-360` and `hubwide.go:440-538`: read the pair-reconcile caller and the editor's `copyStagedToHub` load check.
3. `checkHubModule`, the `reconcileTaskPair` call sites, `RemoveLocalOverrides`' body and `clone.go:118-140`: to confirm the editor check is `CheckLoad`, that removal iterates registered modules, and how the clone records worktree results.
4. `wire.go:1172-1190` and `1236-1250`: to confirm the pair reconcile runs before Seed-Child at create.

I created no throwaway repository.
