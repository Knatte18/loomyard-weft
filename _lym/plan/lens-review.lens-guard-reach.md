```yaml
lens: guard-reach
outcome: reported
```

Guard-reach lens findings:

- **MEDIUM — Card 2 / D5 (old name refused on every write): the editor path skips the guard.**
  - The `MovedAway` refusal sits only in `configengine.Set` and `ValidateLocal`.
  - `lym config loom` opened in the editor at the worktree layer goes through `configengine.Edit` (`internal/configcli/configcli.go:159`). At the default layer it goes through `copyStagedToHub` and then `validateHubFile`, which runs `configengine.Load` (`internal/configcli/hubwide.go:502-531`).
  - A saved `discussion:` block in `loom.yaml` reaches only `warnUnknownKeys` (`internal/configengine/config.go:263`), which warns and passes.
  - So a person can still write `loom.discussion.<key>` through the editor, with no refusal naming `motif.discussion.<key>`.
  - No card guards `editOne`/`configengine.Edit` or `copyStagedToHub` for `MovedAway` keys.
- **LOW — Card 6 / D3: the branch order stubs a retired module's emptied standalone worktree file instead of removing it.**
  - Card 6 checks stub (hub base only), then `SparseBaseHeader` (any other base layer), then remove.
  - A standalone checkout's worktree `tapestry.yaml` has `Base` true, so it becomes header-only.
  - D3 (`decision-record.md:94`) says the pass removes a worktree's emptied `tapestry.yaml`. Header-only is reserved for `loom` files (`decision-record.md:97`).
  - No later reconcile can remove that file, since `tapestry` is unregistered and `ReconcileAll` only walks `configreg.Modules()` (`internal/configsync/configsync.go:227`).
- **LOW — Card 4, `perchHardCap`: the owner routing needs the cap key, not the perch.**
  - "routes the discussion perch's raise through `MotifConfigSpec`" is wrong when the discussion perch's own hard cap is 0.
  - `caps.HardKey` is then `loom.review.hard_max_bounces`, and the way forward would route a `loom` key through the `motif` spec.
  - Today's code compares `caps.HardKey` to the perch's hard key (`internal/loomcli/circling.go:463-467`). Card 4 should state the same comparison for `reviewbudget.HardKey("discussion")`.
- **LOW — Card 5, `PrepareRunSettings` moved-away refusal: it names the area, not the leaf.**
  - `refuseMovedKeys` judges only a module object's top-level keys (`internal/configreg/runsettings.go:107-119`).
  - `{"loom":{"discussion":{"max_bounces":1}}}` would be refused naming `motif.discussion`, not the full key `motif.discussion.max_bounces` the acceptance criterion asks for.
  - Card 5's row covers only `tapestry.implementer`, so the leaf case is untraced.

Out of lens, one sentence: whether hubforge's template boards carry a `motif.yaml` base, which the strict `LoadMotifConfig` inside `LoadConfig` now needs, is the forced-edits lens's to check.

Tool calls:
1. grep for `PrepareRunSettings`/`LayerRunSettings`/`runprofile.Load` callers and `withHubRiskBudget` — to find every settings-block read site the D4 move must reach.
2. grep for the fabricengine commit staging and hubforge reconcile use — to check that the walk's commit of a file the pass removed reaches `git add`.
3. grep for `StageAndCommit` and the `CodeWorktree` commit — to confirm that `git add --` stages a removed tracked path.
