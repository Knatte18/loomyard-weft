---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "No Go file under internal, cmd or contracts names ClearProjectRunStatus; the method, its doc.go line and its test are gone, and backdateBoardFile and boardFileWritten stay in use at raddlefile_test.go:241, 449 and 472."
  - id: F2
    status: resolved
    answer: "ConfigSpec's RetiredKeys now holds the eight split keys under the categories they held (none for the models, judge and budgets; guard for the fans and auto_accept). ValidateLocal admits a none key and refuses a guard key (configengine/layers.go:383-392). TestLoadConfig_Loads gains the split.reviewer_model local row and TestLoadConfig_Refuses the split.reviewer_fan row. The summary's Design-decisions bullet now describes the default/worktree warning and the local-layer category rule."
  - id: F3
    status: resolved
    answer: "TestReconcileHubWideAt_ProfilesStillLoadAfterARecipesBlocksDrop gains an arras row: a tuned light arras block holding loom.split keys and defaults.arras go through ReconcileHubWideAt and the reinterpretations, the flagged lines are asserted and runprofile.Load must pass. internal/configsync/testdata/profiles-flat.yaml shows no diff against the merge base, so it again records the pre-move template."
  - id: F4
    status: resolved
    answer: "The summary's blast radius line now reads hub, which covers the hub-wide profiles.yaml reinterpretation, the board run lock and record upsert changes, and batten's start guard and cleanup."
  - id: F5
    status: resolved
    answer: "decisionDeps no longer holds raddleEntryTask; raddleFilingRefusal tests only the store marker (raddleFiled) and the board holding every proposal part (raddleBoardFiling), and the EntryNoLongerATask row is gone."
  - id: F6
    status: resolved
    answer: "Both ClearMotifRun's and ClearDoneRun's docs now name only the status and child-recipe records."
  - id: F7
    status: resolved
    answer: "The UnderTheRowsOwnStatus row is gone; TheRowClaimsItsStatusOnlyUnderAnotherProducersStatus keeps only the Raddle-Write status case."
  - id: F8
    status: resolved
    answer: "childrecipe_test.go holds no arras row."
---

Round 2 is incremental over the fixes for F1 to F8.
I read every diff piece, the decision record, the change description and the commits of the range.
I also read the code each focus question needed: `configengine.ValidateLocal`, `configreg.PrepareRunSettings`, `refuseRetiredKeys`, `checkProfileRecipes`, the reworked configsync test, and `decision.go`'s filing refusal.

Every prior finding is resolved, and no changed hunk carries a BLOCKING defect.
Grep over `internal`, `cmd` and `contracts` finds no remaining use of `RecipeArras`, `OfferedRecipeNames`, `FilingMark`, `RaddleModePerch`, `PerchSplit`, `HoldsSplitPerch`, `ActionSplitApproval`, `NameRaddleBouncer`, `ClearProjectRunStatus` or `raddleEntryTask`.
`arras` remains only in the profiles reinterpretation and its tests, the configsync tests and fixture, shedrun's retired-name test row, `runprofile/doc.go` and the glossary row the record keeps.

Focus answers:

- `ClearProjectRunStatus`: neither production code nor any test reaches it; it is deleted.
- `ConfigSpec`: a local, run_settings or profile document holding `split.reviewer_model`, `split.fixer_model`, `split.judge`, `split.max_bounces` or `split.hard_max_bounces` passes `ValidateLocal`, as their former `none` category allowed.
  One holding `split.reviewer_fan`, `split.fixer_fan` or `split.auto_accept` is refused, as their former `guard` category did.
  `refuseRetiredKeys` refuses only keys listed in `RetiredWayForward`, which is empty for loom, so it lets the split keys through.
  The hub layers never consult `RetiredKeys`, so the summary's claim that a hub-layer split key gets the unknown-key warning holds, and so does commit d7c8c8e's message.
- configsync: the new row drives a tuned `light.arras` block and `defaults.arras` through `ReconcileHubWideAt` and requires `runprofile.Load` to pass afterwards.
  The fixture has no diff against the merge base.
- Merge danger: `hub` covers the profiles reinterpretation, the board run-lock and record-upsert changes, and batten's start-guard and cleanup changes.
- `raddleFilingRefusal`: no branch or seam detects a family filing any more.

## Rejected

- The F2 fix weakened a stated reason for the arras drop, but the drop itself is still correct.
  `ReinterpretArrasDropped`'s doc (`internal/runprofile/reinterpret.go`), `runprofile/doc.go`, the change description's profiles bullet, and the configsync test's `arrasBlock` comment all say a block holding `loom.split` keys keeps `profiles.yaml` from loading.
  Since F2, that holds only for the guard keys (`split.reviewer_fan`, `split.fixer_fan`, `split.auto_accept`): a block holding only `split.max_bounces` and `split.hard_max_bounces`, as the test's does, loads.
  The drop is still right, because the record asks for the profiles' arras blocks and `defaults.arras` to go and the recipe no longer exists; only the stated reason is too broad.
  It is not raised here because the gap is below BLOCKING and this incremental round admits only BLOCKING new findings.
  A later round or task could narrow those sentences to the guard keys, or give the recipe's removal as the reason.
