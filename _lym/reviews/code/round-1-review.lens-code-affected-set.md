```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change, I listed what calls, reads or describes it and checked whether the diff left any of it wrong.

**Per change: what depends on it, and whether it is covered**

- **Recipe file, `recipes.ArrasRecipe`, `shedrun.RecipeArras`, registrations in loomrecipe/shedcli/battencli:**
  - Covered: callers in loomrecipe (names, bouncerrows, tests), shedcli table, battencli wire/cleanup, the board store check, docs/overview, the glossary and beamcli doc.
  - The only remaining "arras" names are in runprofile (needed by the reinterpretation), two test rows and the glossary row.
- **`shedrun.OfferedRecipeNames` removed:** covered. shedcli `lookup`, `ValidateRecipe` and their tests now use `RecipeNames`.
- **Family filing removed (`convertRunEntry`, `endsAsFamilyProject`, filing mark, `MarkFiled` and `ClearStatus` seams):**
  - Covered: the run lock, record upsert, battencli start guard, commit paths, `SetBoardStatus`, cleanup, `restoreDoneRunRecords`, loomcli wiring, envkit and the intentionally-nil seam table.
  - Not covered:
    - `boardengine.ClearProjectRunStatus` lost its only production caller.
    - The `ClearDoneRun` comment still names the filing-mark records.
    - `decisionDeps.raddleEntryTask` and the "entry no longer a task" branch remain, and a test comment now misdescribes them.
- **Split perch and perch mode (`PerchSplit`, `SplitConfig`, segment rows, rubric stencil, `RaddleModePerch`, the `SplitPerch` seam, the `Perch` flag, `perch-outcome`, the propose/approve branches, the decision refusals):**
  - Covered: the loomengine config, caps, review/judge code, move table and template; the loomcli segment maps and wiring tests; the shedrecipe intentionally-nil list; the stencils registry and rubric test; the raddle proposal spec; the raddle agent stencil; overview.
  - Not covered: the `loom.split.*` keys were not added to `RetiredKeys`, which the module's own convention uses to retire keys.
- **`stopclass.ActionSplitApproval` removed:** covered. The action order, table, test, the overview autonomy table and the `ActionRaddleProposal` text all changed. The orch text renders from the table, and no stencil names the action.
- **Profiles reinterpretation (ID and function renamed, behaviour widened):** covered. The configreg registration, order test and comment, runprofile doc and the configsync test rows changed.
- **`raddleWriteEnv` and `raddleModeRules` signatures changed:** covered. Every caller and test was updated, and `RaddleTable` still uses `slug` for its prompt.
- **loomrecipe allowed-imports comment changed:** covered. loomrecipe still imports loomengine (perch and budget key names, darn verify attempts).
- **Declared PATTERN changes:** none declared. No `pattern/` file names any removed symbol.
- **Commit messages:**
  - No `Pattern-Departure` or `Loosened-Check` trailers.
  - The d7c8c8e message claims a hub holding a `loom.split` key gets "the ordinary unknown-key warning". That holds only for the default and worktree layers (see finding 2).

**Findings**

1. **BLOCKING, design.** `internal/boardengine/raddlefile.go:350` (`ClearProjectRunStatus`)
   - Its only production caller, loomcli's `RaddleFileDeps.ClearStatus` closure, is removed, so only a test reaches it. That breaks `PATTERN-test-only-code`: a function only tests call must not live in a production file.
   - The diff keeps it alive: it adds `TestClearProjectRunStatus` (`raddlefile_test.go:403`) and rewrites the docs at `doc.go:455` and `raddlefile.go:346`.
   - Fix: delete the method, its test and its doc lines.
   - Evidence: the grep shows callers only in `raddlefile_test.go:414` and `:429`; the removed seam is in piece 015 (`raddlewiring.go`).
2. **MEDIUM, design.** `internal/loomengine/config.go:688` (`ConfigSpec`, `RetiredKeys`)
   - The `loom.split.*` keys left the template and `Categories` but were not listed in `RetiredKeys`. Retiring a key that way is how this module already handles the `pr` and `shedOnlyKeys` keys.
   - Without that entry, the local layer, and run_settings through `checkLocalDocument`, refuse the unit outright instead of judging it by its old category. Before the change, `split.reviewer_model`, `split.fixer_model` and `split.judge` (category none) were legal in a pair's local file.
   - So a local `loom.yaml` holding one now fails to load. The summary and the d7c8c8e commit message claim only the ordinary unknown-key warning, which applies to the default and worktree layers alone.
   - Evidence: `configengine/config.go:333-334` ("The machine and local layers are skipped, since each refuses a unit the template lacks"); `configengine/layers.go:102-103`; `configreg/runsettings.go:83-97`.
3. **LOW, consistency.** `internal/battencli/cleanup.go:152`
   - The `ClearDoneRun` doc still says a failed removal "writes the status, child-recipe and filing-mark records back". `restoreDoneRunRecords` no longer writes a filing mark.
   - Evidence: `cleanup.go:152`, and piece 008, which removes the filing-mark write.
4. **LOW, consistency.** `internal/loomcli/decision_test.go:155` and `internal/loomcli/decision.go:1357`
   - The diff rewrote the `entryNotTask` comment to "as a filing that ended it leaves it". A raddle filing ends its entry done (`EndRaddleEntry`) and never changes its kind.
   - The only writer that turned the run's entry into a non-task was the removed family conversion. The `raddleEntryTask` seam and the "or when the run's entry is no longer a task" clause in `raddleFilingRefusal` now describe a path no filing takes.
   - Fix: correct the comment, or drop the seam with the rest of the family filing.
   - Evidence: `decision_test.go:155`; `decision.go:1357` and `:1821-1828`; piece 010, which removes `convertRunEntry`.

Tool calls:
1. One grep/sed batch: loomrecipe's loomengine imports, `RaddleTable`'s use of `slug`, the `entryNotTask` comment, docs mentioning `raddle-approve`, and boardengine `doc.go` 450–458. My context lacked the loomrecipe import uses and the current test comment.

No throwaway repositories were created.
