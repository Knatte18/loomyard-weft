# Lens review — recipe-config-by-recipe

```yaml
lenses: [coverage, row-validity, forced-edits, guard-reach, way-forward]
reports: lens-review.lens-<lens>.md
```

- coverage 1, BLOCKING — local fixtures used guard keys that the motif local layer refuses: fixed as proposed, Card 7 uses `max_bounces: 1, timeout_min: 30`, Card 8 uses `timeout_min: 30`.
- coverage 2, BLOCKING — the strict `motif` load needs a `motif.yaml` base that fixtures lack: fixed as proposed, Card 4 has every loom seed helper and the named fixture files write `motif.yaml`, and the new rows hold both bases.
- coverage 3, MEDIUM — `commitOldRunSettings` cannot write the row's settings: fixed with my own change, Card 8 commits `board.json` through `gitkit.CommitFile` and drops the helper from Uses.
- coverage 4, MEDIUM — the walk test does not assert the commits: fixed as proposed, `assertClean` on the board, prime and pair.
- coverage 5, MEDIUM — the D3 restore is untested: fixed with my own change, a failed-walk step breaks `drift.yaml`, which the cross pass does not read, so the failure lands after the local pass.
- coverage 6, MEDIUM — no test runs `lym config tapestry`: fixed as proposed, a `TestCommand_FromNonGitDirectory` row on Card 7.
- coverage 7, LOW — the walk fixture names no worktree: fixed as proposed, every worktree and local file is placed in the pair.
- coverage 8, LOW — an emptied worktree `loom.yaml` over a hub base goes unreached: disputed, the branch holds no data and the lens rule excludes it.
- row-validity 1, BLOCKING — Card 8 local guard key: fixed, same as coverage 1.
- row-validity 2, BLOCKING — Card 7 local guard key: fixed, same as coverage 1.
- row-validity 3, BLOCKING — missing motif base for the `LoadConfig` rows and other fixtures: fixed, same as coverage 2.
- row-validity 4, BLOCKING — the Card 6 acceptance row has no loom base for `LoadTapestryConfig`: fixed as proposed, a header-only `loom.yaml` was added.
- row-validity 5, BLOCKING — the standalone row's header-only end state cannot hold after loom's own turn: fixed as proposed, the row asserts the moved line and no `discussion` key.
- row-validity 6, MEDIUM — the `commitOldRunSettings` input: fixed, same as coverage 3.
- row-validity 7, MEDIUM — `logcapture` inside a parallel test: fixed with my own change, a new top-level, non-parallel test `TestLoadConfig_WarnsOfADiscussionBlockInLoom` that names the global logger.
- row-validity 8, MEDIUM — the mail assertion is vague: fixed as proposed, two literal lines.
- row-validity 9, LOW — Card 2's `TestSet` row repeats Card 5's: fixed as proposed, Card 2's row is dropped and Card 5's row asserts the `--layer` way forward.
- row-validity 10, LOW — the exact-byte assertion on `jacquard.yaml`: fixed as proposed, header prefix plus parsed value.
- row-validity 11, LOW — Card 6 local row guard key: fixed, `timeout_min: 30`.
- row-validity 12, LOW — Card 9's profile source is unstated: fixed as proposed, the row's own `profilesYML` with a literal parsed result.
- forced-edits 1, BLOCKING — the shedcli tests rely on a bare `discussion` scalar refusing: fixed as proposed, both are listed on Card 4 and break `driver:` instead.
- forced-edits 2, BLOCKING — `TestFullEnv_FillsEverySeam` names `tapestry`: fixed as proposed, listed and switched to `jacquard`.
- forced-edits 3, MEDIUM — unlisted fixtures that load loom without a motif base: fixed, same as coverage 2. The fixtures must be seeded, not the load made lenient: a hub base stays strict.
- forced-edits 4, MEDIUM — `loomReviewBudget`'s template fallback loses the Discussion cap: fixed as proposed, the fallback reads `MotifConfigTemplate()`.
- forced-edits 5, MEDIUM — the `stepRunSettings` closed-key row: fixed as proposed, listed on Card 5 and renamed to `motif`.
- forced-edits 6, LOW — `TestReconcileHubWideAt_SeedOnlyFileFollowsItsTemplate` is unlisted: fixed as proposed, listed on Card 4.
- forced-edits 7, LOW — the `configsync.go` file comment goes stale: fixed as proposed, Card 6 updates it.
- forced-edits 8, LOW — a retired module's file error names `lym config tapestry`: fixed, same as way-forward 1.
- forced-edits 9, LOW — the `smoke_helpers_test.go:127` comment: disputed, it is the doc comment of `fastDeadlineLoomConfig`, which Card 4 already lists.
- guard-reach 1, MEDIUM — an editor save of a `discussion:` block in `loom.yaml` is not refused: disputed. D5 refuses old names on the set paths it lists and only warns on the default and worktree load layers, and an editor save is validated through that load. A local editor save meets `ValidateLocal`, which refuses it.
- guard-reach 2, LOW — a standalone worktree `tapestry.yaml` gets a header instead of being removed: fixed as proposed, a retired module's file is removed at every layer but the hub base.
- guard-reach 3, LOW — `perchHardCap` routes by perch, not key: fixed, same as way-forward 2.
- guard-reach 4, LOW — the `refuseMovedKeys` refusal names the area, not the leaf: fixed as proposed, it walks the leaves, with a `PrepareRunSettings` leaf row on Card 5.
- way-forward 1, MEDIUM — the pass's file error points at the refused `lym config tapestry`: fixed as proposed, an empty `Module` for a retired module's file, so the error names the file alone.
- way-forward 2, MEDIUM — the discussion hard-cap raise names a key `motif` lacks: fixed as proposed, the owner is picked by `caps.HardKey`, with a `TestPerchHardCap` row.
- way-forward 3, LOW — the `Set` way forward drops `--layer`: fixed as proposed.
- way-forward 4, LOW — the `ValidateLocal` way forward only covers a file that already holds the key: fixed as proposed, both steps are named.
- way-forward 5, LOW — stub-then-remove lists the path twice: fixed with my own change, with `RemoveRetiredStubs` the pass removes the emptied file at once in one result, and Card 6 has a row for it.
