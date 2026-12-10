```yaml
lens: affected-set
outcome: reported
```

Affected-set lens: what each card's change forces outside the card, and which cards cover each set.

**Per change: the set found, and the cards that cover it**
- **Shuttle runner session-end hook (cards 3, 5).** Runner construction sites that spawn a run's sessions:
  - `loomcli/wiring.go:529`, `loomcli/looparm.go:122`, `gatecli/cardfixer.go:119`, `battencli/wire.go:1287` and `battencli/drive.go:462` are covered by card 5.
  - `webstercli/wiring.go:205` is not covered. It is the runner behind `lym webster recover-batch`, `fix-verify`, `fix-plan` and `begin-batch`.
  - `pairteardown/cancel.go:254` and `battencli/cancelcmd.go:459` are left out on purpose by card 5's Bound.
  - `orchcli`, `tendercli`, `creelcli`, `shuttlecli` and `burlercli` runners are not a run's sessions.
  - Coverage is partial.
- **`Result.Usage` read at every outcome (card 1).** Readers are `shedadapters/roundusage.go:143-159`, `shedadapters/burlerreview.go:435` and `burlerengine/handoff.go:68`. Card 1's ImpactSummary covers them. Struct literals in `bouncer_usage_test.go:49` and `burlerreview_test.go:549` still compile with the new fields. Covered.
- **`parsedTranscript.tokens` returning the split (card 1).** Its one caller is `Claude.SessionUsage` (`claudeengine/usage.go:294,304`), which card 1 edits. Covered, though card 1 lists `tokens` under Uses; that belongs to the handler.
- **`applyDraftRule` re-sign (cards 13, 16).** The one caller is `board.go:131`, which card 13 covers. No test calls it directly. Covered.
- **`checkNewSlugs` / `newSlugError` re-sign (card 14).** The one caller is `board.go:152`. No test calls them directly. Covered.
- **`Board.Promote` / `PromoteTo` (card 13).** Callers are `boardcli/cli.go:190` and `board.go:395`, both covered by card 13.
- **No-Finalize-row recipes now include raddle (card 23).** Readers:
  - `finishesAsSketch` (`loomcli/wiring.go:211`) is covered by card 23.
  - `checkLoomContract` / `recordOnly` (`shedbuild/loomcontract.go:52`) is covered by card 23's claim.
  - `arbiterRecipeDescription` (`loomcli/arbiterprompt.go:38`) is not covered.
  - Coverage is partial.
- **Recipe name list (card 23).**
  - `shedrun.RecipeNames`, `ValidateRecipe` callers (`seed.go:172`, `battencli/wire.go:1477`), `loomrecipe` `RecipeEngines`, `embeddedRecipes`, `RowNames`, `Rows` (`names.go:29,63,77,101,117`), `battencli` `childRecipeSupported` and `unsupportedChildRecipeRefusal` (`wire.go:556,562`), and `runprofile/template.yaml` are covered by card 23.
  - `docs/overview.md` is covered by card 27.
  - `contracts/orchrole/orch-role.md:42` lists the recipes batten drives and is not covered.
  - `battencli/cleanup.go:154` (beam create's removal of a done motif run's records) reads motif by name only; raddle never needs it. Not affected.
- **`RunState` gains `Role` and `Model` (card 3).** No reflective test walks `RunState`. Held.

**Findings**

1. **BLOCKING, design, card 5 (`05-usage-wiring.md`, Intent's runner list).** The method finds the runner construction sites by hand and misses `webstercli`'s hub runner.
   - Evidence: `internal/webstercli/wiring.go:205`, set through `setRunner` at `wiring.go:403-406`. It is the `Starter` of `RecoverBatch` (`websterengine/recoverbatch.go:339`), the plan fixer (`planfixer.go:158`) and the verify fixers (`verifyfixer.go:213`).
   - Webster's Master runs these as separate `lym webster` processes inside a tapestry run. The recovery agents and the verify and plan fixers write no usage file, so D12's "every agent session a run spawns" is not met, and D13's tapestry cells undercount.
   - Card 5's claim that "Webster's master and its forks … the gate fixers" covers Webster is incomplete.
   - Fix: add `webstercli`'s hub wiring (`websterCLI` wire at `wiring.go:205`) to card 5's targets, with the hook installed beside `SetNotifier`.

2. **MEDIUM, consistency, card 23 (`23-raddle-recipe.md`).** `arbiterRecipeDescription` keys on the absence of a Finalize row and describes every such recipe as a Discussion run.
   - Evidence: `internal/loomcli/arbiterprompt.go:38-39` returns "a task's Discussion: its decision record is written, reviewed and stored on the board entry, and the run lands no code".
   - A raddle run has no Finalize row, so its arbiter prompt would misdescribe it. Its pinning test is `internal/loomcli/recipekeyed_test.go:65`.
   - No card lists `arbiterRecipeDescription` or the `TestRecipeKeyedWiring` row for it. Card 23 adds only the `finishesAsSketch` row.
   - Fix: card 23 edits `internal/loomcli#arbiterRecipeDescription` to describe a recipe with a `RaddleFile` row. `TestRecipeKeyedWiring`'s raddle row asserts that fragment.

3. **LOW, consistency, card 27 (`27-raddle-docs.md`).** The orch role's recipe list goes stale.
   - Evidence: `contracts/orchrole/orch-role.md:42` reads "drives the task's run inside it, tapestry, motif, darn or sampler as the board entry's `recipe` says". Once card 23 admits raddle as a batten child recipe, this is false.
   - Card 27 edits only the glossary and `docs/overview.md`.
   - Fix: card 27 adds `contracts/orchrole/orch-role.md` to its Prosa targets, naming `raddle` in that list.

**Tool calls**
- Callers of `applyDraftRule`, `checkNewSlugs`, `newSlugError` and `Promote`, reflective `RunState` tests, `SessionUsage` literals and `finishesAsSketch` callers: to confirm each re-sign's caller set, which the pre-read did not enumerate.
- `LoomFinalizeEngine` and `recipeHasEngine` readers, `MakeSketch` callers and `RecipeMotif` production references: to find every reader that keys on a no-Finalize recipe or names motif.
- `arbiterprompt.go:25-50`, `battencli/cleanup.go:135-175` and `loomrecipe/names.go:20-40`: to read the readers the previous grep found.
- `ValidateRecipe` and `RecipeNames` callers, and non-Go files listing the recipes: to find recipe-list readers outside the cards.
- `orch-role.md` and the loom specs, grepped for motif, Sketch and promote: to confirm which list is stale.

No throwaway repository was created.
