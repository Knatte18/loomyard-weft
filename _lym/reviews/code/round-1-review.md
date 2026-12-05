---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/boardengine/raddlefile.go#ClearProjectRunStatus
    summary: Board.ClearProjectRunStatus lost its only production caller (the removed RaddleFileDeps.ClearStatus seam), so only a test reaches it, which PATTERN-test-only-code forbids; the diff adds TestClearProjectRunStatus to keep it alive
    fix: "Delete the method `ClearProjectRunStatus` and its doc comment in internal/boardengine/raddlefile.go. Delete the line `// ClearProjectRunStatus clears a run status from a filed project and releases no member.` in internal/boardengine/doc.go (line 455). Delete `TestClearProjectRunStatus` in internal/boardengine/raddlefile_test.go. Keep the helpers `backdateBoardFile` and `boardFileWritten`: the subtests at raddlefile_test.go lines 241, 487 and 510 still use them."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/loomengine/config.go#ConfigSpec
    summary: The loom.split.* keys leave the template without RetiredKeys entries, so a pair's local loom file or a run_settings/profile block still holding a formerly local-legal key (split.reviewer_model, split.fixer_model, split.judge, split.max_bounces, split.hard_max_bounces) is now refused as not in the template, and the summary's and d7c8c8e's claim of only an unknown-key warning is wrong for those layers
    fix: "In ConfigSpec's RetiredKeys map in internal/loomengine/config.go, add the removed keys with the categories they held: `split.reviewer_model`, `split.fixer_model`, `split.judge`, `split.max_bounces` and `split.hard_max_bounces` as `none`; `split.reviewer_fan`, `split.fixer_fan` and `split.auto_accept` as `guard`. These are the module's existing retirement mechanism, configengine/layers.go:102-103 and the ValidateLocal branch at layers.go:383-392. Add a row to an existing loomengine ConfigSpec or local-validation table test asserting that a local document holding `split: {reviewer_model: x}` passes ValidateLocal and one holding `split: {reviewer_fan: x}` is refused. In _lym/landing/summary.md, replace the Design-decisions bullet that begins `A hub that still holds a loom.split.* key` with text saying a default- or worktree-layer key is warned as unknown and kept until `lym config reconcile`, and a local-layer key is admitted or refused by its former category. Unverified: which existing loomengine test table takes the new row most naturally."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/configsync/configsync_test.go#TestReconcileHubWideAt_ProfilesStillLoadAfterARecipesBlocksDrop
    summary: No test now drives a hub profiles.yaml holding a tuned arras block with loom.split keys and defaults.arras through ReconcileHubWideAt to a file that loads; the arras rows were dropped and the historical profiles-flat.yaml fixture was stripped of its arras content, though a break here leaves profiles.yaml unloadable for every run start
    fix: "In internal/configsync/configsync_test.go, add a case to TestReconcileHubWideAt_ProfilesStillLoadAfterARecipesBlocksDrop, or a subtest beside it: a hub profiles.yaml whose `light` profile holds `arras:\\n    loom: {split: {max_bounces: 4, hard_max_bounces: 5}}` and whose defaults hold `arras: light`. Run ReconcileHubWideAt with Apply, then assert that the resulting file loads through the module's CheckLoad (or runprofile's loader), holds no `arras` key under `light` or `defaults`, and that the result lists the flagged drops. Restore the arras blocks and `defaults.arras: solid` in internal/configsync/testdata/profiles-flat.yaml, since that fixture records the template as it stood before the key move. Unverified: that the restored fixture still passes the flat-file subtests at configsync_test.go:890-950; if it does not, keep the fixture as the diff leaves it and rely on the new case."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:51
    summary: "The Merge danger blast radius `loom` names less than the diff can break: the change reinterprets the hub-wide profiles.yaml that every batten start reads, and changes boardengine's run lock, record upsert and FileRaddle, batten's start guard and cleanup, and the loom config keys"
    fix: "In _lym/landing/summary.md, change the line `**Blast radius:** loom` to `**Blast radius:** hub`."
  - id: F5
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/loomcli/decision.go#raddleFilingRefusal
    summary: The raddleEntryTask seam and the "run's entry is no longer a task" case of raddleFilingRefusal detected only a family filing, which the change removes, and the diff rewrote the test comment to a false claim ("as a filing that ended it leaves it"); EndRaddleEntry marks the entry done and keeps its kind
    fix: "In internal/loomcli/decision.go, remove the `raddleEntryTask` field from decisionDeps, its closure in newDecisionDeps (around line 1821), and the call in raddleFilingRefusal. Change the condition `if isTask && !held` to `if !held`. Drop `or when the run's entry is no longer a task` from the doc comment, and change `In the last two cases` to `In that case`. In internal/loomcli/decision_test.go, remove the `entryNotTask` field with its comment, the `raddleEntryTask` line in decisionFake.deps, and the `EntryNoLongerATask` row of TestDecisionCalls_RefusedOnAFiledRaddleRun."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/battencli/cleanup.go:152
    summary: The ClearDoneRun doc still says a failed removal writes back the filing-mark records, which restoreDoneRunRecords no longer does
    fix: "In internal/battencli/cleanup.go line 152, change `writes the status, child-recipe and filing-mark records back.` to `writes the status and child-recipe records back.`"
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/loomshed/raddlefile_test.go:598
    summary: The UnderTheRowsOwnStatus row of the reworked TheRowClaimsItsStatusOnlyUnderAnotherProducersStatus subtest duplicates the tasks-shape row of EachShapeFilesOnceWithItsStepsInOrder (same fixture, same steps commit, file, notify, end_entry)
    fix: "In internal/loomshed/raddlefile_test.go, drop the `UnderTheRowsOwnStatus` row of the TheRowClaimsItsStatusOnlyUnderAnotherProducersStatus subtest and keep the `UnderAnotherProducersStatus` row. Unverified: that the shapes test runs its tasks-shape row under the fixture's default status producer `Raddle-File`, which the lens read at raddlefile_test.go:91."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/battencli/childrecipe_test.go:31
    summary: "The new {\"arras\", false} row checks the same unknown-name refusal as the existing {\"no-such-recipe\", false} row; the seed-level refusal of arras is pinned in shedrun's TestValidateRecipe"
    fix: "In internal/battencli/childrecipe_test.go, delete the row `{\"arras\", false},`."
---

### [BLOCKING] ClearProjectRunStatus is now test-only code

**Location:** `internal/boardengine/raddlefile.go#ClearProjectRunStatus`

**Issue:** The method's one production caller was loomcli's `RaddleFileDeps.ClearStatus` closure, which the diff removes along with the family-filing repair (piece 015, `raddlewiring.go`).
`git grep ClearProjectRunStatus` now finds only the definition, the doc.go line and `TestClearProjectRunStatus` in `raddlefile_test.go`.
`PATTERN-test-only-code` says a function only tests call never lives in a production file.
The decision record's added entry asks for the whole family filing to go.
Instead the diff rewrites the method's doc and adds a new test that keeps it alive.

### [MEDIUM] loom.split keys were dropped without RetiredKeys entries

**Location:** `internal/loomengine/config.go#ConfigSpec`

**Issue:** At the base, `split.reviewer_model`, `split.fixer_model` and `split.judge` were `CategoryNone`, and so were the split budget keys from `reviewbudget.Categories`.
That made them legal in a pair's local loom file and in run_settings and profile blocks, which go through `checkLocalDocument`.
After the diff they are neither template keys nor `RetiredKeys`.
`ValidateLocal` (`configengine/layers.go:394-395`) refuses such a unit with "key ... is not in the loom template", and `warnUnknownKeys` skips the local layer by design (`configengine/config.go:333`).
The module already retires keys through `RetiredKeys` (the `pr` keys, `shedOnlyKeys`, `tapestryPlanKeys`).
The summary and commit d7c8c8e say a leftover key gets only the ordinary warning, which holds for the default and worktree layers alone.

### [MEDIUM] No end-to-end test of the arras drop through the profiles reconcile

**Location:** `internal/configsync/configsync_test.go#TestReconcileHubWideAt_ProfilesStillLoadAfterARecipesBlocksDrop`

**Issue:** The diff deletes both arras rows of this test.
It also edits `testdata/profiles-flat.yaml`, a fixture of the template from before the key move, to remove its arras blocks and `defaults.arras`.
`TestReinterpretArrasDropped` pins only the rewritten bytes, not that the result loads after the follow.
A break leaves a hub's `profiles.yaml` unloadable, and every run start on the hub then fails.

### [MEDIUM] Blast radius understates what the diff can break

**Location:** `_lym/landing/summary.md:51`

**Issue:** The diff reinterprets the hub-wide `profiles.yaml`, which batten reads for every task's start, and changes the board's run lock, record upsert and raddle filing.
It also changes batten's start guard and cleanup, and the loom config keys.
`loom` names one module of that set.
The door call `one-way` is right: the reinterpretation rewrites a hub file and drops tuned blocks, and a revert does not restore them.

### [LOW] raddleEntryTask is leftover family-filing detection

**Location:** `internal/loomcli/decision.go#raddleFilingRefusal`

**Issue:** A run's entry stopped being a task only through `convertRunEntry`, which the diff removes.
`EndRaddleEntry` marks the entry done and keeps its kind.
The branch now covers no path a filing takes, and the rewritten test comment in `decision_test.go` describes one that does not exist.

### [LOW] Stale filing-mark mention in ClearDoneRun's doc

**Location:** `internal/battencli/cleanup.go:152`

**Issue:** The doc comment still lists the filing-mark records among those a failed removal writes back.

### [LOW] Duplicate row in the reworked Raddle-File status-claim subtest

**Location:** `internal/loomshed/raddlefile_test.go:598`

**Issue:** The own-status row repeats the shapes test's tasks-shape case, with the same fixture and the same expected steps.
Only the other-producer row pins behaviour no other test holds: the status claim.

### [LOW] Redundant arras row in TestChildRecipeSupported

**Location:** `internal/battencli/childrecipe_test.go:31`

**Issue:** `childRecipeSupported` admits only listed names, so `"arras"` and `"no-such-recipe"` exercise one behaviour.

## Rejected

- shedrun `seed_test.go`'s "retired arras name" row duplicating the "unknown" row: kept. It pins the goal's explicit requirement that a seed naming arras is refused as an unknown recipe, beside the table's existing former-name rows.
- The `profiles-arras-dropped` reinterpretation mishandling anchors, aliases or merge keys: traced case by case. An anchor anywhere in the entry flags it, an alias or merge key flags it, and an alias inside a dropped block leaves its anchor elsewhere intact.
- The board now accepting `recipe: arras` on a write: the board validates no recipe name, so arras is stored like any unknown name and refused at the seed, which the goal permits.
- A hub `loom.yaml` still holding a `split:` area failing to load: LoadConfig decodes leniently and the default and worktree layers only warn; F2 covers the local layer.
- A legacy run state recording mode `perch`: no recipe can start or resume such a run now that the arras recipe is gone, and the default branches treat it as auto.
