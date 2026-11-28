```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I looked for what reads or asserts it and checked whether that is left wrong.

**Per change, the set found, covered or not**

1. `raddleRefusal` renamed to `startRefusal` (startguard.go). Readers are `refuse`, `raddleStartRefusal` and the `startguard_test.go` rows. No other reference is left anywhere in the repository. Covered.
2. Seam `rowWritten` replaced by `recordRow`, plus the new signatures of `checkDarnRecord`, `missingRecordRefusal` and `recordWritePending` (decision.go). Callers are `decisionVerb`, `decisionReplaceVerb`, `preRun` and `decisionFake.deps` in decision_test.go. Nothing outside decision.go names the old symbols. Covered.
3. The `decisionWay*Record*` constants became functions that name the row. They are used only in decision.go and its tests.
   - Decision help text is updated (decision.go:2161).
   - `docs/overview.md:1101` still names `goto --to Record-Write`, but that passage describes darn only, and darn is unchanged. Covered.
4. New refusal in batten's start guard (`storedRecordStartRefusal`, `StoredRecord` seam). The batten package doc (cli.go) and the startguard.go file header are updated. Batten's help text does not list raddle's start refusals either, so it is not made stale. Covered.
5. New refusal at the first loom start (Step 1c in `seedAndCommitBootstrap`).
   - The `seedAndCommitBootstrap` doc and loomcli doc.go are updated.
   - The `bootstrapStageSeed` constant doc, `stepKindForBootstrapStage` and the meaning of `shedverbs.KindUnseeded` are not updated: finding F2.
   - The `lym loom start` help (start.go:510–540) lists its refusal kinds and leaves this one out: finding F3.
6. `loomrecipe.NeedsStoredRecord` and `NoStoredRecordRefusal`, plus the recipekeys.go file header. The header is updated. The callers are the two start sites, and their tests use the exported opener. Covered.
7. New `recordWriteEngine = "RecordWrite"` constant in loomcli, checked against PATTERN-code-conventions "Named constants": finding F1.
8. Repository rule docs and stencils:
   - No `contracts/specs` file, stencil or skill describes the start guard, raddle's start refusal or the record-row refusals of the decision verbs. None is left stale.
   - The only mention under `contracts/stencils/parent` is "as Record-Write renders it", about a fenced body. It is unaffected.
9. Commit messages and departures: none of the range's commits carries a `Pattern-Departure:` or `Loosened-Check:` trailer.
   - The renamed missing-record table rows in decision_test.go keep their `want` lists.
   - The "Record-Write record missing with" prefix became "record row's record missing with", which loosens no assertion.
   - Nothing needs a trailer.
10. Declared PATTERN changes: the directive declares none, so there is nothing to land.

**Findings**

- **F1.** BLOCKING, design. `internal/loomcli/decision.go:631-632`.
  - Summary: the new `recordWriteEngine = "RecordWrite"` declares the engine name a second time, in loomcli, rather than once in the registry package.
  - The registry already spells it as literals at `internal/shedrecipe/registry.go:28` and `:65` and `internal/shedrecipe/entries_recordwrite.go:16`.
  - PATTERN-code-conventions "Named constants" (`pattern/PATTERN-code-conventions.md`) asks for "one named constant, declared once and referenced everywhere". Its debt clause says a change touching an existing literal moves it into the table and never adds another.
  - Fix: export a constant from shedrecipe beside `LoomSeedEngine` (registry.go:69) and use it in loomcli.
- **F2.** LOW, consistency.
  - Locations: `internal/loomcli/sharedbootstrap.go:51-54` (the `bootstrapStageSeed` doc), `internal/loomcli/step.go:8-14`, and as evidence `internal/shedverbs/step.go:33-35`.
  - Summary: the stored-record refusal now comes back at `bootstrapStageSeed`, so a first `lym loom step` reports it as kind `unseeded`.
  - Both the stage's doc ("writing loom's shedrun.Seed or while seeding the status file") and `KindUnseeded`'s doc ("the status file … could not be seeded … for a reason other than the file already existing") describe a write failure. A deliberate refusal before any seed is attempted is something else. The diff updated only the `seedAndCommitBootstrap` doc (sharedbootstrap.go:79-81).
- **F3.** NIT, consistency. `internal/loomcli/start.go:531-538`.
  - Summary: the `lym loom start` help lists the refusals start raises (merge in progress, driver not parked, owned elsewhere, pause, act rule). It does not mention the new first-start refusal of a jacquard entry with no stored record.

**Tool calls**

1. grep across the repository for the renamed or removed symbols and the old refusal wording: callers outside the diff were not in context.
2. grep of docs/overview.md and the specs for jacquard, Record-Seed and decision-add descriptions: the docs were not in context.
3. sed of the overview passage at 1060–1110 and grep of two stencils and specs: to judge whether the Record-Write wording there is darn-only.
4. grep of overview and specs for documentation of raddle's start refusal and stored records: to judge whether the start guard is documented anywhere.
5. grep plus sed of the `lym loom start` help and `lym batten run` help: help texts were not in context.
6. grep of the `shedverbs.KindUnseeded` definition: its meaning was not in context.
