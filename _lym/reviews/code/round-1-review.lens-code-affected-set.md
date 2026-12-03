```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff forces outside the lines it touches.

**Per change: the affected set found, and whether it is covered**

1. **`AdmitTaskStart` now reserves a kind and model, and has new failure paths.**
   - Callers: `internal/beamcli/dobbydeps.go:561` and `dobbyengine.admitStart` (`starts.go:618-638`). No signature change. Covered.
   - Docs:
     - `docs/reference/claude-accounts.md:155-163` was updated. Covered.
     - `internal/dobbyengine/doc.go:123` and `starts.go:138` still read correctly. Covered.
     - `claudeengine/doc.go:225-235` still reads correctly. Covered.
     - `internal/shuttleengine/accountkeeper.go:23` (the `ReserveAccount` contract) is left wrong for the new case of a set kind with an empty model. Not covered: F1.
   - Tests: no existing test asserted an empty reservation; the new test is `accountpick_integration_test.go:116`. Covered.
2. **`loomrecipe.FirstSessionOf` and the package doc.**
   - `internal/loomrecipe/doc.go` was updated. Covered.
   - `docs/overview.md:354`'s module row for `loomrecipe` describes only assembling the Shed. Not covered: F3, NIT.
3. **`shedrecipe` session tables, `StartsWithoutSession` and `SessionModelKey`.**
   - `internal/shedrecipe/doc.go` was updated. Covered.
   - `PATTERN-shed-recipe-registry`: the tables register no producer, row or block gate, so the rule is not touched, and an engine left out of both tables falls to found=false. Covered.
   - `docs/overview.md:355` row: F3, NIT.
4. **Registry engine names turned into constants.**
   - `LoomRecordEngines` and every registry key that changed agree with the recipes' `engine:` values. Covered.
5. **Exported model-key vars (`darnengine.WriterModel`, `driftengine.ExpectModel`, `loomengine.{Discussion,Plan,Parts,Raddle}Model`).**
   - `plan.go:143`, `parts.go:89` and `raddletable.go:137` switched. Covered.
   - `internal/loomengine/discussiontable.go:161` still spells `shuttleengine.ModelKey{Module: MotifModule, Key: discussionModelKey}` inline. Not covered: F2, NIT.
   - The darn writer and drift expect seats name no `ModelKey` literal (`driftengine/seats.go:191` resolves `cfg.ExpectModel`), so they cannot drift.
6. **Seam allowlists (`loomrecipe`, `shedrecipe`).**
   - Both commits carry `Loosened-Check:` trailers naming `TestToldGeometryInvariant_AllowlistOnly` and the added import.
   - The seam test's header says the list "needs no list upkeep beyond a genuine new dependency", so the addition is sanctioned upkeep. Covered.
   - `loomengine` was already on the list, and it already reaches `lymcwd` transitively, so the transitive geometry reach is the existing precedent.
7. **`PATTERN-config-key-names`.** The new error names its key through `configengine.KeyName` (`accountpick.go:78`). Covered.
8. **Declared PATTERN changes.** The directive declares none. Nothing to check.
9. **Commit messages.** The `Root-Cause:` trailer names the empty `ReserveAccount("", "")` call that the diff removes. Covered.

**Findings**

- **F1 — LOW, consistency.** Location: `internal/shuttleengine/accountkeeper.go:23`.
  - The `ReserveAccount` contract says "An empty kind or model leaves the rate to the account's own measurements". The diff now passes a set kind with an empty model when the model-spec setting is empty (`accountpick.go:75-77`).
  - `rateOf` then rates that reservation by its kind, not by the account: it tries `byKindModel[launch]`, then `byKind[launch.Kind]` (`claudeengine/forecast.go:109`).
  - That launch also records its model as `default` (`unnamedModelKey`, `claudeengine/statusline.go:24`), never `""`. So the reserved key never matches the launch's kind-and-model key.
  - The interface doc, or the empty-model case in `firstSessionKindAndModel`, needs to change so the two agree.
- **F2 — NIT, consistency.** Location: `internal/loomengine/discussiontable.go:161`.
  - The Discussion-Write chair seat still spells its `ModelKey` inline.
  - The diff exported `loomengine.DiscussionModel` for that setting (`keys.go:17`) and switched the plan, parts and raddle seats to their vars. The discussion seat alone was left out.
- **F3 — NIT, consistency.** Location: `docs/overview.md:354-355`.
  - The module rows for `internal/loomrecipe` ("assembles the `*shedengine.Shed`…") and `internal/shedrecipe` ("the engine registry…") do not mention the pre-run first-session reader or the per-engine session tables the diff adds to them.

**Tool calls**

1. Read `pattern/PATTERN-shed-recipe-registry.md` and grepped docs and Go for admission and reservation mentions. The manifest had not read that pattern file or searched the docs.
2. Read `claudeengine/doc.go:220-240`, `shuttleengine/accountkeeper.go:15-30` and the `docs/overview.md` module rows. These are the reservation contract docs and module table that the first search surfaced.
3. Grepped every `ModelKey` literal outside `shuttleengine`. This finds the seats that the new exported vars should replace.
4. Grepped for existing `AdmitTaskStart` tests and for the readers of the drift and darn model keys. This checks whether any test or seat asserts the old empty reservation.

No throwaway repositories created.
