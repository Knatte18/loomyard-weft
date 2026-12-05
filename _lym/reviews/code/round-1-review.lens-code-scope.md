```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. It traces each change in the diff to a goal point or added decision, and checks for unrequested scope and for decisions no change builds.

**Decisions**
- G1: remove `arras` from the whole repository: recipe file, registration, profiles, code paths, config keys, doc and contract lines.
- G2: find what still selects arras, and say in the change description what took its place.
- G3: an entry or seed naming `recipe: arras` is refused or read as an unknown recipe.
- G4: `docs/research` stays unchanged.
- A1 (added after Discussion): full removal of:
  - the recipe and its names
  - the split perch: `loom.split.*`, `PerchSplit`/`SplitConfig`, the Raddle-Review rows
  - raddle perch mode: `RaddleModePerch`, `HoldsSplitPerch`, the `SplitPerch` seam, raddleparser's `Perch` flag and `perch-outcome` check, the approve and propose perch branches, the decision verbs' perch refusals
  - the family filing: `convertRunEntry`/`endsAsFamilyProject`, shedrun's filing mark and battencli's reads
  - the `loom-rubric-raddle-review` stencil
  - `ActionSplitApproval` and its orch-text row
  - profiles' arras blocks and `defaults.arras` through a reinterpretation
  - all of it in four separate commits.

**Per change → decision**
- `contracts/recipes`, `recipes.go`, the `loomrecipe` embedded map and lists, the `shedcli` table, `shedrun.RecipeArras`/`OfferedRecipeNames`, battencli `childRecipeSupported`, the boardengine `checkOfferedRecipe` refusal → G1, A1 (recipe and names).
- shedrun `ValidateRecipe` naming every recipe, and the new `seed_test` row "retired arras name" → G3.
- `loomengine` split keys, caps, config, review and judge resolution, move-table rows, template; `configreg` tests; loomcli segment maps and wiring; the `loomshed` Raddle-Bouncer names and interrupt policies; the `envkit` segment → A1 (split perch).
- `RaddleModePerch` and its mode text; `HoldsSplitPerch` and the split-perch fixture; `RaddleWrite.SplitPerch`; raddleparser `Perch` and `perch-outcome`; propose and approve perch branches; decision-verb perch refusals; `raddlecontext` Perch; the raddle spec's Perch mode section → A1 (perch mode).
- boardengine `convertRunEntry`/`arrasProjectOf`/`endsAsFamilyProject`, the run-lock allowance, the record-upsert exemption; shedrun `filingmark.go`; battencli start guard, commit paths, `SetBoardStatus` and cleanup reads; loomcli `MarkFiled`/`ClearStatus` seams, `skipAfterFamilyFiling`; loomshed `raddleFile` family branches → A1 (family filing).
- `loom-rubric-raddle-review.md`, its embed and its registry entry → A1 (stencil).
- stopclass `ActionSplitApproval` and the `docs/overview.md` autonomy-table row → A1 (stopclass and orch text).
- runprofile `ReinterpretArrasDropped` and its ID, the configreg registration, the configsync fixture and test rows, the runprofile doc and template → A1 (profiles).
- `docs/overview.md`, the weaving glossary, the beamcli doc, the `raddle-template-agent` line, the raddle recipe header → G1 (docs and contracts).
- `_lym/landing/summary.md` "What selected it, and what took its place" → G2.
- Forced by a traced change: `arbiterprompt` branch, `recipekeyed_test`, `decisionreplace_test` `RecipeWithoutCodeReview` moved to raddle, `settinglookup_test` key switched to `code.reviewer_fan`, `hardenerrecipe_test` testtiming comment, `seam_enforcement_test` comment, `TestFileRaddle` repoint subtest re-based on a plain filing, the `raddlewrite_test` `GotoInAutoMode` row, the `raddlefile_test` claim-status subtest re-based on auto mode.
- Traces to no decision: `TestClearProjectRunStatus`, a new test in `raddlefile_test.go` that keeps alive a family-filing-only method (finding 1).

**Per decision → changes**
- G1: built (above), with one stale comment left (finding 3).
- G2: built in the summary.
- G3: built through the seed refusal; the board now stores `recipe: arras` as it stores any recipe name, which G3 permits.
- G4: no `docs/research` piece in the diff.
- A1: built, except `ClearProjectRunStatus` and the `raddleEntryTask` family detection (findings 1 and 2). Commits `bfc2a01` (recipe), `d7c8c8e` (split perch and perch mode), `f1bacaf` (family filing) and `573aef7` (profiles) land as four separate commits, as A1 asks.

**Findings**

1. MEDIUM, scope. `internal/boardengine/raddlefile.go:346-350`, `internal/boardengine/doc.go:455` and `internal/boardengine/raddlefile_test.go:403`.
   - A1's family-filing removal is incomplete: `Board.ClearProjectRunStatus` stays, and its only production caller, loomcli `raddleFileDeps.ClearStatus`, was deleted by this diff (piece 015). `git grep` now finds callers only in tests.
   - The diff also adds a new `TestClearProjectRunStatus` that pins the leftover, which no decision asks for.
   - Fix: delete the method, its doc line and the test.
2. LOW, scope. `internal/loomcli/decision.go:1357` and `1372-1381` (`raddleEntryTask`), with the `decision_test.go` `entryNotTask` comment from piece 015.
   - The "run's entry is no longer a task" branch existed to detect a family filing that turned the run's entry into a project. Only that filing reached it.
   - The rewritten test comment, "as a filing that ended it leaves it", is wrong: `EndRaddleEntry` marks the entry done and keeps its kind as task.
   - Fix: drop the seam and that branch.
3. LOW, consistency. `internal/battencli/cleanup.go:152`.
   - The `ClearDoneRun` doc still says a failed removal "writes the status, child-recipe and filing-mark records back".
   - The filing mark and its restore were removed in `restoreDoneRunRecords`, so the comment is a stale family-filing mention left behind by the change.

No tool calls made. No throwaway repositories created.
