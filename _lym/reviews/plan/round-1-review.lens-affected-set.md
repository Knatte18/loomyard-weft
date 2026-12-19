```yaml
lens: affected-set
outcome: reported
```

Task: affected-set lens. For each card's change, I list the readers and namers I found and which cards cover them.

**Per change: the set found, and the cards that cover it**

- **Card 6** removes `TestPRReviewGateFailureMail` and `TestNoticeSeams_StampTheNoticesTheyPost`. Outside their own two files, only dated `docs/research/speed` and `docs/research/codex` reports name them. `loom-landing.md:103,187` name the file `prreview_mail_integration_test.go`, which stays. Covered.
- **Card 7** deletes `stencilpins_integration_test.go` and removes `TestLoomResumeRefusesWithoutLiveDriverAndBootstrapHealsAnOriginRecord`. Nothing outside the files names them, apart from dated reports. Covered by card 7.
- **Card 10** replaces the three per-language copiers. The callers are inside `planglyph`, including `glyphchain_fileonly_test.go`. Covered by card 10.
- **Card 12** removes the planglyph `tier1` tests, `encloseat_integration_test.go` and `newDeltaFixtureRepo`. Nothing outside planglyph names them, apart from dated reports. Covered.
- **Card 11** changes `delta.go`'s header text. Card 11 covers it.
- **Card 14** removes `rewriteOverview` and `richOverview`. Readers: `rewrite_test.go` and `overlay_test.go:27`. Covered by cards 14 and 16.
- **Card 15** removes `TestValidate_*`. Keep reasons that name them: `validate_test.go:181`, `handle_test.go:118` (`TestValidate_HandleConsistency`), `parse_test.go:805` (`TestValidate_CardNumbering`). `pattern/PATTERN-sole-parsers.md:72` names only the kept zero-findings test. Covered by card 15.
- **Card 16** deletes `amendment_test.go`, `approve_test.go` and `rewrite_test.go`. The only outside match is `internal/loomshed/amendment_test.go`, a different file. Covered.
- **Card 19** removes the loomrecipe variant files.
  - `hardenerrecipe_test.go:26`'s keep reason and the `loom-landing.md:68` row are covered by card 19.
  - The helpers `withCurrentSettingNames` and `renameSettingRefs` are used only inside `blockrecipes_test.go`. They are not covered (finding 3).
- **Card 20** deletes four rule files. Their helpers are covered by card 20's helper clause.
- **Card 21** deletes `reviewbudget_test.go` and the routing tests.
  - The `resume_test.go:242` comment sits in the doc of `TestBounceRouting_StuckContinuesAtDeclaredTarget`, which card 21 deletes, so it goes with that test. Covered.
  - The helpers `assertReviewBudget` and `builtProducer` are used only in `reviewbudget_test.go`. They are not covered (finding 2).
- **Card 23** removes or folds `newPriorPlanStencilsDir`, `seedMotifConfig`, `seedTapestryConfig`, `seedLensesConfig`, `seedLoomAndTapestry` and `planTableLayout`/`discussionTableLayout`. Callers: `priorplan_test.go`, `config_test.go`, `arras_test.go`, and `plan_test.go`, `parts_test.go`, `partsplan_test.go`. Covered by card 23.
- **Card 25** replaces `TestPlanTable` and `TestDiscussionTable`.
  - `cmd/lym/pathrules_test.go:61` names `TestPlanTable` in the comment above `pathRules`; line 57 names only `plan_test.go`, which stays.
  - The keep reason at `loomengine/discussion_test.go:49` is on `TestProducerSpecs_SkillsAndParentDirective`.
  - The `loom-landing.md` rows at :52-55 name the deleted files and `partsPlanHooks`.
  - Card 25 covers all of these.
- **Card 27** folds the burlerengine fakes and profiles.
  - `webster-shed.md:139` names `fakeShuttle`, `fakeHandle` and `halfScript`.
  - `clusterTestConfig` is used at `review_test.go:119` and `assist_test.go:328`; `profile_test.go` uses the profile fixtures.
  - Card 27 covers these. The `fakeShuttle` in `seatengine` and `shedarbiter` is a different type and is not affected.
- **Card 29** deletes `fix_test.go`. Its helper `fixInstructionFiles` is also called from `engine_test.go:101`, inside `TestEngine_HalvesRenderEngineBlocksForTheirOwnEngine`, which only card 30 deletes. Not covered (finding 1).
- **Card 30** removes the template tests. The keep reasons at `template_test.go:105` and `:200` are covered by card 30.
- **Card 31** says the keep marker at `parentreview_test.go:585` goes with its test. That marker belongs to the kept `TestParentCopyPath`, and its reason names "the settle test", which card 31 folds away. Not covered (finding 4).
- **Guard allowlists keyed on test files of the six packages:**
  - `cmd/lym/tiersleep_test.go:21` keys on `validateprogress_test.go`, and card 2 keeps that file.
  - `burlercli/wiring_test.go:878`, `webstercli/wiring_test.go:910` and `tools/codestats/scan_test.go:122` name `cli_test.go`, which stays (cards 5 and 9). Card 5 names the first two; `tools/codestats/scan_test.go` is named nowhere in the plan, but the file stays.
  - `shedcli/parity_test.go:8` keys on `parity_test.go`, which stays.
  - `shedrecipe/entries_simple.go:60` names `coverage_guard_test.go`, which stays.
  - `pathrules_test.go:58,61` names `plan_test.go`, which stays (card 25).
  - `tools/sandbox/SANDBOX-CORE-SUITE.md:320-322` names `driverlaunch_test.go`, `driverspec_test.go` and `smoke_driverstrand_test.go`, which stay (cards 3 and 9).
  - `pattern/PATTERN-loom-core.md:29` names `builderbudget_test.go`, which stays.
  - All covered.

**Findings**

1. **MEDIUM**, consistency, cards 27 and 29.
   - Card 27 moves `fix_test.go`'s helpers "so the engine-flow card can delete `review_test.go` and `fix_test.go` whole", but leaves out `fixInstructionFiles` (`fix_test.go:67`).
   - `engine_test.go:101` calls it, inside `TestEngine_HalvesRenderEngineBlocksForTheirOwnEngine`, which only card 30 deletes.
   - So once card 29 deletes `fix_test.go`, the package does not build. Card 29's own flow rows for the fix half's instruction files also need the helper.
   - Fix: add `fixInstructionFiles` to the helpers card 27 moves into `rig_helper_test.go`.
   - Evidence: `internal/burlerengine/fix_test.go:67`, `internal/burlerengine/engine_test.go:55,101`.

2. **LOW**, consistency, card 21.
   - Card 21 says of `reviewbudget_test.go` that "its helpers moved to the rig". Card 18 moves only `setBudgets` and `budgetsOf`.
   - `assertReviewBudget` and `builtProducer` are used only inside that file, and no card says where they go once it is deleted.
   - Fix: name them in card 21, moving them to `escalation_test.go` where the budget rows use them, or deleting them.
   - Evidence: the function list of `internal/loomrecipe/reviewbudget_test.go`; a grep shows the two helpers used only in that file.

3. **LOW**, consistency, card 19.
   - `blockrecipes_test.go` holds the helpers `withCurrentSettingNames` and `renameSettingRefs`, used only in that file.
   - Card 19 deletes the file whole, and its block rows read the testdata "as `TestTapestryBlocks` does", which needs those helpers. Neither card 18 nor card 19 places them.
   - Fix: card 19 moves them into `recipe_test.go`.
   - Evidence: the function list of `internal/loomrecipe/blockrecipes_test.go`; a grep shows the 7 uses only in that file.

4. **LOW**, consistency, card 31.
   - Card 31 says "The `//testtiming:keep` marker at `parentreview_test.go:585` goes with its test". That marker belongs to `TestParentCopyPath`, which card 31 keeps.
   - Its reason reads "which the settle test derives from the function under test", and card 31 folds that settle test (`TestSettleParentAsk`) into `TestParentAskAndAssistRecordMoves`.
   - Fix: the marker stays, and its reason names the table's settle rows.
   - Evidence: `internal/burlerengine/parentreview_test.go:583-586`.

Tool calls:
1. A repo-wide grep for the loomcli and planglyph names that cards 6, 7, 10 and 12 remove, to find namers outside those packages, which the manifest lacked.
2. A grep for the removed file, test and helper names of the other four packages outside their packages.
3. A grep inside the four packages and `pattern/`, `cmd/` and `tools/` for keep reasons and comments naming removed tests and helpers.
4. Reads of the `engine_test.go` test list and line 101, the `resume_test.go:236-246` comment, the `discussion_test.go:45-52` keep reason, and the guard allowlists keyed on test files, to place each namer in its owning test.
5. Reads of the `cmd/lym/pathrules_test.go:52-64` comments, and test names in `pattern/`, `tools/sandbox` and the no-fake inventory, to check card 25's comment edit and kept-file namers.
6. A read of `parentreview_test.go:578-600`, to confirm which test owns the keep marker card 31 cites.

No throwaway repositories created.
