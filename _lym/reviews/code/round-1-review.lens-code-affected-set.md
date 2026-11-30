```yaml
lens: code-affected-set
outcome: reported
```

The code-affected-set lens found three LOW findings and nothing at BLOCKING or MEDIUM. Every row-keyed table, test, doc and rule document I traced is updated, apart from the gaps below.

**Per change: the affected set and whether it is covered**

1. **New `Ahead-Check` row in the jacquard recipe.**
   - Covered: the recipe header's main-line and no-`on_stuck` lists; `interruptpolicy.go:65`; `timingspans.go:66`; `TestEntryNumbers`; `TestRouting_ProgressAt`; `TestTapestryBlocks`; `wantProducerTable`; the `TestSequence_FullRunBlocksAtMergeIn` comment; the battencli stage numbers; `docs/overview.md:1086-1088`.
   - Searched with no stale hit: the `NameRecordSeed`/`NameDriftBaseline`-keyed tables (only `interruptpolicy` and `timingspans`, both updated); docs and skills that name Record-Seed then Drift-Baseline (none); hard-coded "6.10"-style stage numbers outside the updated tests (none).
2. **New AheadCheck registry entry and `Env.AheadCheck`.**
   - Covered: `registry.go`, `registry_test.go`, `conformance_test.go`, `fixture_test.go`, `envkit.FullEnv` with its `//lym:seam` lines, the loomcli and battencli `intentionallyNil` tables with their trailers, `shedbuild` `engineMinimalConfig`, the loomcli `wire`.
3. **New check-session role and stencil.**
   - Covered: `stencils.go` embed, registry and `roleOpeningStencils`; `markers_test.go`; the shuttleparity seat catalog.
   - Not covered: `agentconfig`'s role list, and the seat's `ConfigRole` (finding 1).
4. **Two new `tapestry.plan_ahead` settings.**
   - Covered: `tapestry.yaml`, `TapestryConfig`, `TapestryConfigSpec` categories, `FullKeyName`, the load refusals and `tapestry_test`. No other doc or skill names the keys.
5. **Board `ahead_of` field, setter and render.**
   - Covered: replay `replayFields`, `cloneTasks`, rename, `removeEntry`, prune, `withoutRunFields` (sketch), the `UpsertPayloadKeys` doc, the `scopeChanged` doc, `boardengine/doc.go`, and the replay `changeEntry`/`addEntry` paths (both run `normalizeTask`).
   - Not covered: two status writers that bypass the clear (finding 2).
6. **`SetStatusPushed` refactored onto `writePushed`.**
   - Callers (`landingdeps.go:271`, `runpusher/parentseams.go:222`) need no change; the refusal text for a status write is unchanged.
7. **`PairRecordsSnapshot` and `ErrRecordsTipUnreadable`.**
   - The one caller is `aheadwiring.go`; the `recordsreads.go` file header is updated.
8. **`PastPlanApproval`.**
   - The one caller is `countsAsPlanned`; the `names.go` header is updated.
9. **PATTERN and rule documents.**
   - Covered: `PATTERN-sole-parsers` lists the plan-ahead record and verdict file. The new tracked files sit under `_lym/loom`, built from `LoomDurableDirRel`, as `PATTERN-lym-files` asks.
   - The directive declares no PATTERN change, so "Declared PATTERN changes landed" raises nothing.
10. **Stencil wording, against the acceptance criterion.** It asks the session to read the task's record and every snapshot, write ahead or wait with one reason per dependency, and edit nothing else. The stencil carries each: Steps 1, 2 and 4, plus "Write nothing else" and "never edit them". Covered.
11. **Commit messages.**
    - Each `Loosened-Check` trailer names its test and a structural cause: batten runs no Ahead-Check row, and the entry fills `SnapshotWait` and `Now` (`entries_aheadcheck.go`, `deps.Now = env.Now` and the `SnapshotWait` closure). Both hold.
    - No `Pattern-Departure:` or `Root-Cause:` trailers.

**Findings**

1. **LOW · consistency · `internal/shedrecipe/entries_aheadcheck.go:1021` (the `AheadCheckTable` seat).** The new `ahead-check` session role has no `agentconfig` role, and its seat sets no `ConfigRole`, so `agents.yaml` cannot give the check session skills or an effort.
   - The drift judge's seat names one at `internal/driftengine/judge.go:204` (`ConfigRole: agentconfig.RoleDriftJudge`).
   - `agentconfig` lists every started role in `internal/agentconfig/config.go:19-53`, and `ahead-check` is not among them.
   - I did not confirm what an empty `ConfigRole` resolves to.
   - Fix: add a `RoleAheadCheck` to `agentconfig`'s roles and set it as the seat's `ConfigRole`, or confirm an empty `ConfigRole` is the intended default.
2. **LOW · consistency · `internal/boardengine/doc.go` (the added "It is a run fact like the status: any write that leaves the entry with no run status clears it").** Two status writers assign a non-run status directly, without `clearEndedRunFacts`, so the documented invariant does not hold for them.
   - `internal/boardengine/raddlefile.go:441` (`EndRaddleEntry`, done) and `internal/boardengine/draft.go:45` (draft).
   - `Save` does not normalize (`store.go:429-441`).
   - Neither path reaches a jacquard run's own entry today, so this is the claim's accuracy, not a live bug.
   - Fix: run `clearEndedRunFacts` in those two writers, or narrow the doc sentence to the writers that clear it.
3. **LOW · consistency · `internal/loomcli/aheadwiring.go:1415` (`countsAsPlanned` → `peerRecipe(nil, dependency)`).** A dependency with no board `recipe` is judged against tapestry, but such an entry runs `board.default_recipe`, which ships as `darn` (`internal/boardengine/template.yaml:3`).
   - The `peerRecipe` default (`internal/loomcli/peers.go:263-265`) suits the peers pane, not this new reader.
   - A darn dependency standing at a row tapestry shares past approval, such as `Finalize`, counts as planned. It then yields up to `snapshot_wait_min` on a plan it will never have, instead of waiting at once.
   - Fix: resolve an empty recipe through the board's `default_recipe`.

**Tool calls**
1. Grepped repo docs, specs, skills and Go for Record-Seed→Drift-Baseline mentions, stage numbers, board field docs and the new keys: the manifest held no repo-wide search for stale mentions.
2. Grepped for Go tables keyed by `NameRecordSeed`/`NameAheadCheck` and docs naming Drift-Baseline, to find row-keyed tables the new row must join.
3. Read the Drift-Baseline mentions in the board-policy skill and overview, and tables keyed by `NameDriftBaseline`, to confirm no row-order text went stale.
4. Grepped for where the `drift-judge` and `ahead-check` roles are registered, and for board field specs: the manifest held no role registries.
5. Read the `agentconfig` role list and the board skill's field mentions, to see whether the new role needed registering.
6. Grepped how a seat's `RolePrefix` maps to an `agentconfig` role (`ConfigRole`), to confirm the seat lacks one.
