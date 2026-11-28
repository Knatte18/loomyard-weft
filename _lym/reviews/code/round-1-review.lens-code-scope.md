```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to the board entry's Goal points and the record's Added-after-Discussion entries.

**Changes and what they trace to**
- C1, `internal/battencli/wire.go` (`childRecipeSupported` and `unsupportedChildRecipeRefusal` name jacquard) and `childrecipe_test.go`: traces to G1. The test is forced by C1.
- C2, `internal/loomcli/arbiterprompt.go` (a `PlanWrite` recipe with no `DiscussionWrite` row reads "driven from its stored decision record") and the `recipekeyed_test.go` row and doc: traces to G2, since the entry names arbiterprompt.go. Without it, a jacquard run's description would still say "driven from discussion". The test is forced by C2.
- C3, `tools/tokencount/shed.go` `countedRecipes`: traces to G3. The `main.go` doc, `count_test.go` and `time_integration_test.go` edits are forced by C3, because the header and error wording follow from `recipeList`.
- C4, `internal/reportengine/runs.go` `runRecipes`, its file header and the `doc.go` line 30 line: traces to G4. The header and doc edits are forced by C4. The `runs_test.go` jacquard row is forced too.
- C5, `timingspans.go`: `jacquardPhaseTable` is tapestry's table without the DiscussionWrite and Motif families, which are tapestry's Discussion families. Its `doc.go` line 132 sentence comes with it. Traces to G5.
- C6, `loomPhases` puts `NameJacquard` and `NameRecordSeed` under PhaseSetup, which is Preflight's phase. Both tables use it. Traces to G6. The `timing_test.go` row is forced by C5 and C6.
- C7, `cost.go` `costCellRecipe` and the ComputeCost key, their doc and `doc.go` lines 165–166: traces to G8 (D9). The `cost_test.go` `tapestryRun` storedRecord parameter, the existing calls and the new row are forced by C7.

**Goal points and the changes that build them**
- G1, batten's admitted child recipes and their refusal: C1.
- G2, loomcli's lists in arbiterprompt.go, arm.go, peers.go and wiring.go: C2. The other three files hold tapestry only in sites G7 keeps:
  - `arm.go:105`, `resolveRecipe` with no seed;
  - `arm.go:334` and `:345`, the `recipeHasEngine` and `recipeIsLoom` fallbacks for an unknown name;
  - `peers.go:264`, empty name;
  - `wiring.go:1465`, `recipeHoldsPlanReview` empty name;
  - `wiring.go:569`, Record-Seed's re-seed to tapestry, which the record's D9 bound calls deliberate;
  - `wiring.go:446`, which is the `tapestry` config module and no recipe list.
  None of these is a closed list on a path a jacquard run walks, so no change is owed.
- G3, tokencount `shed.go`: C3.
- G4, the report's selected run recipes: C4.
- G5, the jacquard phase table is tapestry's without its Discussion families: C5.
- G6, both tables put the Jacquard block row and Record-Seed in Preflight's phase: C6.
- G7, a default that falls back to tapestry with no seed stays tapestry: kept. `sharedbootstrap.go:278` `resolveSeedRecipe` is untouched.
- G8, D9, the cost cell key for a tapestry run with `stored_record` true, with only the key changing: C7.
- Delivers and Exports: met by C1, C4/C5 and C7. Every symbol the diff adds is unexported (`costCellRecipe`, `jacquardPhaseTable`), so "no new symbol" holds.

**Added-after-Discussion entries**
- Arbiter, jacquard stays one recipe and the plan-and-build note is later work: no change in the diff adds a plan or build recipe, a pair handover or a Worktree-Teardown skip. Satisfied, with nothing built.
- Arbiter, the jacq nickname is written after landing: no file in the diff writes `heddle.json` or a nickname line. Satisfied.
- Parent, nickname jacq written after landing: same as the entry above. Satisfied.
- Parent, jacquard gains no motif-run clear: `battencli/wire.go` changes only the admitted list and the refusal, and adds no motif-run clear. Satisfied.

**Findings:** none. Every change traces to a Goal point or is forced by one, and every Goal point is built or kept as the entry asks.

**Tool calls:** none. My inherited context held everything this lens needed.
