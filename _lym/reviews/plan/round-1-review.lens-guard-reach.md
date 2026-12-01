```yaml
lens: guard-reach
outcome: reported
```

Guard-reach lens: whether a real entry point can reach each guard, refusal or branch cards 1–9 add or move, and whether a test still reaches it.

**Per guard, reachable or not**

- **Card 1**
  - `ValidateTrailer` refusal at `CommitAnchoredPathsWithTrailers`: reachable, and still tested (`RefusedTrailerStagesNothing` stays).
  - Same refusal at `Fabric.CommitWithTrailers` and `CommitEmptyWithTrailers`: reachable, but no test is left that reaches it. See F1.
  - `AppendSnapshotTrailers` invalid-tag branch on `Commit`'s born-warp path: reachable, but untested once `TestCommit_InvalidTag_OtherwiseEmpty_NothingCommitted` goes. See F1.
  - `ReachableAnchor` predicate-error stop: reachable through pull's re-anchor.
- **Card 2**
  - Read errors of `FieldCommitPaths` and `FieldCommitSecrets`: reachable (config load and `NewPathsIn` failures).
  - Never-committed refusal: reachable (a path under `.lym`). Wired through the `TestCommit_ResultFields` seam test.
  - Secret-hit refusal: reachable. `TestCommit_SecretPath_RefusedAndCommitsNothing` reaches it.
  - Done with no lock: reachable (`Commit(nil, msg, nil, …)`, or `SkipGit` with weft-only files).
  - Failed warp commit ends the flow: reachable, but the card states no return value and names no engine test. See F2.
  - Failed warp HEAD read becomes a weft failure: reachable. `TestCommit_DirtyWeftIndex…` and the partial-commit tests reach the neighbouring branches.
  - Composition error after a landed warp commit: reachable, untested at the engine (F1).
  - Correspondence write as its own action, failure becomes a landed weft: reachable. The partial-commit test stays.
- **Card 3**
  - `EmptyMarkerMessage` and `MoveRecordWayForward`: reachable, held by the checkout, reconcile and kept `TestAnchorChange` held-lock rows.
  - `WeftAnchorStop` reset branch at `refuseDropLocalAnchorChange`: reachable, but its only engine row goes. See F4.
  - `AnchorSegmentRefusal` link branch: reachable (`add_anchor_integration_test.go:97`, `CrossingALink`).
  - `AnchorSegmentRefusal` reserved branch: reachable, but no engine test is left. See F3.
  - `UnsettledMoveSource`: reachable. The kept failure rows only partly cover it.
- **Card 4**
  - `AnchorChangeRefusal`, other target than a killed record's: reachable through `resume`, but no engine test is left. See F3.
  - Validator-rejected target: reachable, no engine test left, and no core row can hold it (F3).
  - Both-`.lym` refusal: reachable. The kept restore-failure row reaches it (`anchorchange_integration_test.go:584`).
  - `Committed`-set landing: reachable through `seams.fail(true)`.
  - Rollback stop-at-first-failed-undo: reachable through the kept restore-failure row.
  - Integration with no recorded tip and no fetched upstream: reachable only on the resume of a killed integration whose record has no `U`. No test reaches it today or after the plan. See F6.
- **Card 5**
  - `OneURLCloneRefusal` and `needProbe`: reachable, and `TestCloneHub_OneURLRefusals` stays.
  - `RecordsLayoutMessage`, lost-refspec variant: reachable, and the merge test stays.
  - The origin-missing and branch-merge claim branches: reachable, but no engine test is left. See F5.
  - `WeftProbeVerdict`: reachable, and the clone tests stay.
- **Card 6**
  - `UncommittedPaths` short-record skip: reachable through the empty tail of the `-z` split.
  - `OriginOnlyTags` and `RecordsTagOrder`: reachable through `SlugRecordsTags`.
- **Card 9**
  - Both guards can fail through `TestAboveFabric`. On the real tree both pass.
  - I computed the production import closures of `fabricengine`, `fabriccore`, `fabriclayout` and every package fabric's tests import (`tmuxkit`, `reedengine`, `lymbin`, `gitkit`, the other kits and the lower packages). None reaches `fabricengine`, `fabriccli` or a cut module. After card 7, the remaining test imports are all admitted.
  - The `RequireFloor` vacuity branch is reachable only by a broken walk, as intended.
- **Cards 7, 8 and 10**: they add no guard.

**Findings**

**F1 — MEDIUM, consistency.** Card 1 (`01-trailer-and-correspondence-rules.md`) moves trailer and tag validation to the core and deletes every engine test that reached it at `Fabric.CommitWithTrailers` and `CommitEmptyWithTrailers`. It also deletes the one test of `Commit`'s invalid-tag `*PartialCommitError`. Those engine call sites keep the refusal but lose every reaching test; `TestTrailerRules` calls only the core functions.
- Evidence: `commit_integration_test.go:314` (`AnInvalidTrailerCommitsNothing`, deleted), `trailer_test.go:250` (zero-`Fabric` refusal test, deleted with the file), `trailercommit_integration_test.go:174` (`InvalidTrailerKeyIsRefused` on `CommitEmptyWithTrailers`, deleted) and `commit_integration_test.go:233` (deleted). Only `trailercommit_integration_test.go:276` remains, and it covers `CommitAnchoredPathsWithTrailers` alone.
- Fix: keep one engine row per verb entry point, or one table that drives all three verbs.

**F2 — MEDIUM, design.** Card 2 (`02-commit-flow.md`) lists "a failed warp commit ends the flow with no weft commit". It states what `Commit` returns only for weft-side failures (`*PartialCommitError`). Today a warp failure returns a zero `CommitResult` and the plain `fabricengine: warp commit: %w` error, with no `*PartialCommitError` and no push. The card names neither that return nor an engine test that reaches the branch; the core row covers only the action list.
- Evidence: `commit.go:239-243`. Card 2, Intent, lines 84 and 92–93.

**F3 — MEDIUM, consistency.** Card 4 (`04-anchor-change-flow.md`) drops these `TestAnchorChange` rows on the ground that core tables hold them: the validator-rejected target, the reserved segment, and the killed record's other target. The engine call sites stay with no reaching test:
- The reserved-segment branch of `validateAnchorTarget`. `add_anchor_integration_test.go` reaches only the link branch.
- The `ValidateAnchorRel` rejection. It is `lymcwd`'s, which the core cannot import, so no core row can hold it.
- `resume`'s other-target refusal. Only `anchorchange_integration_test.go:414` matches its text.

The card's keep list also names neither the tracked-directory rows nor the no-record held-lock row (lines 328, 366, 376, 406, 423, 432 and 440), and its drop list doesn't name them either. If they go, `requireTrackedAnchorDir` and the real-wired-name check, which stay engine reads, lose every test.
- Evidence: `anchorchange_integration_test.go:318-440`, `anchortarget.go:34-73`, `anchorchange.go:234`.

**F4 — MEDIUM, consistency.** Card 3 (`03-anchor-rules.md`) drops `TestDropLocal`'s `LocalWeftAheadWithAReAnchorNotYetPushed` row, citing the core's reset row. That row is the only one where upstream adds no commits, so it is the only engine input that tells `reset=true` from `reset=false`. The kept `OriginsTipCarriesAnotherMarker` row stops either way. After the drop, nothing pins that `refuseDropLocalAnchorChange` passes `reset=true`.
- Evidence: `anchorstop.go:79-89` and `anchorstop.go:136`.

**F5 — MEDIUM, consistency.** Card 5 (`05-records-layout-rules.md`) moves `TestOriginNamespaceAt`'s message rows (`FetchRefspecUnset`, `CodeFetchRefspec`, `OriginRemoved`, `OnlyABranchMergeSettingLeft`) to the core table. Two engine paths stay with no reaching test:
- The `originMissing` branch, where `ErrRemoteNotConfigured` leads to a claim and the `ErrRecordsLayout` sentinel.
- `recordsStoreClaim`'s `--get-regexp` key pattern for `branch.*.merge` and `remote.origin.push`.

The core parses only the listing, so a wrong pattern in the engine passes every test. `TestOneRepositoryMerge_RefusesARecordsStoreThatLostItsFetchRefspecs` reaches only the lost-refspec variant.
- Evidence: `recordslayout_integration_test.go:101-127`, `recordslayout.go:59-91` and `recordslayout.go:103-105`.

**F6 — LOW, design.** Card 4 (`04-anchor-change-flow.md`) folds "an integration with no recorded upstream tip and no fetched upstream" into `AnchorChangeRefusal` as a plain refusal. Today that error is raised inside `integrate()` after `unwireAtSource` and goes through `rollback`, which rewires the old anchor. The card doesn't say where in the action list the refusal now sits. If it moves ahead of the unwire, no rollback runs.
- The only state that reaches it is the resume of a killed integration whose record has no `U`. Neither today's tests nor the plan reach it.
- Evidence: `anchorchange.go:447-471`.

**Tool calls**
1. `TestAnchorChange` subtest names, `TestOriginNamespaceAt` rows, tests matching `ErrRecordsLayout`, and the trailer refusal rows: the manifest held no test row lists for these files.
2. Callers of `validateAnchorTarget` and `refuseUnsettledMoveSource`, tests carrying the anchor refusal texts, and the trailer refusal rows in `trailercommit_integration_test.go`: needed to see which rows reach the refusals after the cuts.
3. `add_anchor_integration_test.go` refusal rows and the production import closures of the packages fabric's tests import: needed to settle the anchor-target reach and whether card 9's guards pass on the tree.
