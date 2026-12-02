```yaml
lens: coverage
outcome: reported
```

Coverage lens: checking that every decision and acceptance criterion has a planned test that would fail if it broke.

Findings:

1. **BLOCKING** (acceptance walk test, Card 8; acceptance `lym config reconcile --apply` criterion, Card 7): the planned local-file values are local-layer guard keys, so the planned loads of `motif` refuse instead of returning them.
   - Card 8's `loom.local.yaml` holds `discussion: {lenses: twill-discussion}`.
   - Card 7's subtest's `loom.local.yaml` holds `discussion: {reviewer_fan: full, max_bounces: 1}`.
   - `discussion.lenses` and `discussion.reviewer_fan` are `guard` in `internal/loomengine#ConfigSpec` (config.go:680, 689). Card 4 says `MotifConfigSpec` carries those same categories.
   - After the move, `motif.local.yaml` holds a guard key, and `configengine#ValidateLocal` (layers.go:329-331) refuses it on the load both tests assert returns the values.
   - Also, `twill-discussion` equals the template default (template.yaml:6), so even a passing load would not prove the value moved.
   - Fix: use `CategoryNone` keys with non-default values, such as `discussion: {max_bounces: 1, timeout_min: 30}`.

2. **BLOCKING** (Card 4, rows for D5 and D1): Card 4 makes `LoadConfig` call `LoadMotifConfig` strictly over the same dirs, but its new and existing `TestLoadConfig_*` fixtures seed no `motif.yaml` base.
   - Card 4's planned `TestLoadConfig_Loads` and `TestLoadConfig_Refuses` rows give the board dir "a `loom.yaml` base" only.
   - `configengine#load` refuses an absent base layer through `missingBaseError` (config.go:239-241). With `Board` set, the base is `<board>/_lym/config/motif.yaml`.
   - The warning row would fail with "config file …motif.yaml not found" before the warning it asserts. The same holds for the existing anchor-only rows and the "hub stack" rows, which seed `loom.yaml` through `seedLoomConfig` alone.
   - Card 4 lists `seedLoomConfig` under Edit but never says it seeds `motif.yaml`.
   - Fix: state that every loom seed helper, and each new row's board dir, also writes a `motif.yaml` base.

3. **MEDIUM** (Card 8, acceptance walk test, `run_settings` part): `commitOldRunSettings` (ensure_integration_test.go:1209-1212) takes no settings argument. It always commits `{"loom":{"code_max_bounces":2},"drift":{"scope":"full"}}`.
   - Card 8 says the entry holding `tapestry.implementer` and `loom.discussion.max_bounces` is "written with `commitOldRunSettings`". As written, no planned row reaches the `run_settings` cross-module carry (D4).
   - Fix: the card must widen the helper with a settings parameter, updating its existing callers, or commit `board.json` with `gitkit.CommitFile`.

4. **MEDIUM** (D2, D3: commits carry the pass's files): Card 8 asserts that the worktree and local `tapestry` files are gone, but not that the pair's reconcile commit carries the removal.
   - Its assertion list has no `assertClean` on the pair's records checkout, unlike `TestEnsure_MovesOldConfigKeysAndMailsTheMoves`, which asserts `assertClean(t, h.PrimeRecords())`.
   - So a removed `tapestry.yaml` or a created `jacquard.yaml` or `motif.yaml` left uncommitted passes the test. The second walk would not catch it either, since it compares files, not git state.
   - Fix: add `assertClean` for the board, the prime and the pair records checkouts.

5. **MEDIUM** (D3, snapshot and restore): no planned test makes the walk fail after the cross-module pass. So the D3 rule "a walk that fails after the pass leaves each old file as it was and removes each new one" goes untested.
   - This branch guards data loss. The decision record singles out `tapestry.local.yaml`, which sits in `ScratchDir` (`configengine#LocalFile`, layers.go:117-118), not in the `ConfigDir` that `snapshotConfig` lists (walk.go:607).
   - Card 8 edits `snapshotConfig` for it and plans no row.
   - Fix: add one step to Card 8's walk test, mirroring the failed-walk step of `TestEnsure_MovesOldConfigKeysAndMailsTheMoves`: a broken pair `loom.yaml` with `tapestry.local.yaml` present, asserting it is still present after the failed walk.

6. **MEDIUM** (acceptance, the `lym config tapestry` refusal): the broad `configreg` test (Card 5) calls `CheckModuleName("tapestry")`, not the `lym config tapestry` command.
   - Card 7 wires the refusal into `internal/configcli#Command` and plans no test that runs the command.
   - The criterion names `lym config tapestry` itself, and a missed wiring in `Command` would still give the unknown-subcommand refusal, which names no new key.
   - Fix: add a row driving `clihelp.Execute(Command(), …, {"tapestry", "--set", "implementer=weaver"})` that asserts `jacquard`.

7. **LOW** (Card 8, worktree placement): the fixture's worktree `loom.yaml` names no worktree.
   - Its assertions load `motif` "in the pair", while `TestEnsure_MovesOldConfigKeysAndMailsTheMoves`, the model it follows, writes worktree files into the prime.
   - If the implementer writes `loom.yaml` in the prime, the pair's load never sees `discussion.model: opus`.
   - Fix: name the worktree for each fixture file.

8. **LOW** (D3, the removal of an emptied worktree `loom.yaml` over a hub base): no row empties one; every planned worktree `loom.yaml` keeps `code.max_bounces`. Card 6's "removed otherwise" branch for a registered old module's worktree file is unreached. It is not critical, since the file holds nothing.

Tool calls:
- Grepped the `lenses` template for fan names and `commitOldRunSettings` for its signature. The context held neither the fan list nor the helper's body.
