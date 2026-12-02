```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun each set-premise finding's search (F2, F4, F5, F6, F7) and check the fix covers every member.

Findings I left unchecked:
- F1 and F3 are not set-premise findings, so I did not rerun them.
- F4: I did not check whether `editMachine` (machine layer, `internal/configcli/configcli.go:366`) refuses a moved-away key on its own. The ruling names only the worktree path and `copyStagedToHub`, and the decision record's Scope says no `loom.discussion` key is `CategoryMachine`.

**no findings**

- **F2:** I reran Card 4's search over `internal/loomcli` and `internal/webstercli` and mapped every hit to its enclosing function. Every hit is either a listed member or a `_lym/discussion` path, an arbitrary key fixture or a commit message:
  - `TestRunAutonomy_ForcesTheRunsKeysOverARealHub`, `TestPerchHardCap`, `TestWriterFixerOn`, `TestWire_DefaultConfig`, `TestWire_ReviewKeysReachTheEnv` and `partsFixture` are listed.
  - The `arm.go` hits are under `loomReviewBudget`, `circling.go:410` is under `perchHardCap`, `validate.go:427` is under `validatePartsCmd` and `renumber_test.go` is under `TestRenumberDepsFor`.
  - `wiring_darn_test.go` is under `TestWire_DarnRecipe`, and `wiring_test.go:52/62/89` are the two seed helpers, now both listed.
  - The `smoke_helpers_test.go:127` comment sits above the listed `fastDeadlineLoomConfig`.
- **F7:** Outside `docs/research`, the prose files naming an old key are exactly Card 5's twelve `**Prosa:**` targets, plus `pattern/PATTERN-config-layers.md`, which Card 7 edits.
- **F5:** Every plan assertion on cross-pass Moved text now matches as a suffix: Card 7 line 74 and Card 9 line 39. Card 4's `MoveSettings` lines are settings-block lines, not file lines, so the file prefix does not apply to them.
- **F4:** Every editor save goes through `editOne` (including the menu at `menu.go:78`) and so through either the worktree `configengine.Edit` or `editHubWide`→`copyStagedToHub`. Card 2's `ValidateLocal` covers `editLocal`.
- **F6:** The module-file reads in `configsync.go` are at lines 288, 356 and 509, and all three now go through `pending`. The remaining reads are `readTemplateBase` (seed-only template base) and `primeConfig` (the prime worktree's file). The pass never writes either, so leaving them on disk is correct.

Tool calls:
1. Grepped Card 4's search over loomcli and webstercli, to list the F2 set; my context held only the review's three sites.
2. Grepped configcli's editor entry points, to list the F4 set; my context lacked `menu.go`, `editMachine` and `editLocal`.
3. Grepped the `.md` prose for old keys, to list the F7 set.
4. Grepped the plan for Moved-line assertions, to list the F5 set across cards.
5. Grepped the unmapped loomcli files with line text, to see which hits are real keys.
6. Mapped hit lines to their enclosing functions, to match them against Card 4's targets.

I created no throwaway repository.
