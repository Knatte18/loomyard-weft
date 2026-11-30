---
dispositions:
  - id: F1
    disposition: ruling
    reason: "The parent's ruling, recorded as the added entry 'Plan keeps D2 and D3 rule shape for every verb', takes option (b). It is carried out in full in 00-overview.md and cards 5 to 8 and 11, and card 9's parent-tips read is recast the same way."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "Both of the fix's options for TakeoverLandsTheEntryInTheNamespace fail. Installing its own seams breaks D13's sequential rule inside the parallel test. Moving it to shedengine needs fabricengine-only helpers (oneRepoPushRecords, refLines, namespace constants). Instead it commits opaque bytes at the installed TreeStatusRel path, read through a new TreeStatusRelForTest. The file also keeps boardkit for ReconcileFetchesAMovedRecordsBranchIntoItsTrackingRef (onerepository_lifecycle_integration_test.go:310), which no card touches, filed as a board note."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "F1's ruling removes BoltPullNext and BoltPullFacts' judge. So the fix states the same rule in BoltPullRule: a replay that failed any other way ends the flow with its error, the rule asks no field for that state, and a checkFlow row pins it."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "The fix proposed moving the Bolt pull row's commits onto an unclaimed path, but they already sit on one: moved.txt, and moved/bolt.txt in the reconcile row (worktreeseam_integration_test.go:431-432, :543). The InstallReplay call at :204 goes with no move. The other steps are as proposed, and the card also names the pull-warning subtest's fabriccli.Command() use at :469 as a board note."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
---

# Round 1 fixer-report — plan

## Changes

- **F1 (ruling)** — see Rulings.
- **F2** — `06-replay-classification.md`, the `Weft` and fixture bullets. The board helpers `boardEntry`, `boardFileOf`, `withBoardTitle`, `withBoardStatus`, `withBoardCreated` and `boardTitles` stay in `replay_integration_test.go`, which keeps its `internal/boardengine` import, because `pushclasses_integration_test.go:202` and `boltpullfirst_integration_test.go:451-464` still call them.
  The file drops `internal/heddleengine` and `internal/testkit/boardkit`, and `withBoardBody` goes once its one caller moves.
  The card says card 8 moves the `:448` subtest, and it files the `pushclasses` use of the board file as a board note for the last part's guard.
- **F3 (fixed differently)** — `06-replay-classification.md`.
  - The Create target `plan:internal/boardengine_test#TestOneRepositorySecondMachine_AdoptPullAndReplay` and the Delete target for the same test are dropped, and an Edit target for it is added.
  - Only `RejectedBoardPushReplaysOntoOrigin` moves, as a row of `TestBoltReplayByEntry`, and `pairOnBoth` drops `boardkit.InstallReplay`.
  - `TakeoverLandsTheEntryInTheNamespace` drops its `statusJSON` and its `InstallReplay`, and commits opaque bytes at the installed `TreeStatusRel` path, read through `TreeStatusRelForTest`.
  - The file drops `internal/shedrun`, `oneRepoBoardSlugs` and `internal/boardengine`. It keeps `boardkit` for `:310`, filed as a board note.
- **F4** — `03-run-record-seams.md`: `newTakeoverFixture` gains `StatusFile` under its own record root. The ImpactSummary names the addition.
- **F5** — Each of the following asserts the recorded `Mutations` as a literal list:
  - card 8: `TestBolt_PullThenCommitWritten`'s unrelated-path replay row, and the new Bolt pull seam test, `TestBoltPull_ReplaysAMovedBoardAsOneFlow`;
  - card 5: `TestReplayFinalizeCheck`'s set-aside row, whose list includes `tag_created`;
  - card 6: `TestBoltReplayByEntry`'s row for a field changed on both sides.
- **F6 (fixed differently)** — card 8, step 6 of `BoltPullRule`, and a `TestBoltAndHubPullFlows` row.
- **F7** — `02-stencil-source.md`: a new `TestStencilBaseByStamp` subtest, `SkipsARevisionThatDeletedTheStencil`, commits the stencil's deletion between two seeds. The card's claim that the not-found branch is reached now points at that subtest.
- **F8** — `06-replay-classification.md`: the combined row at `:928` is split. Its board half becomes a `TestBoltReplayByEntry` row, and its weft half is held by the kept `Weft` row at `:366`, which the change description names.
- **F9** — `06-replay-classification.md`: the kept `Weft` rows commit opaque bytes under `RunDirForTest(location, "neve")`, a new `export_test.go` accessor over the installed seam.
  The conflict row's file moves to `notes/status.md`, and `statusJSON` goes.
  The self-check added one more change: the set-aside row's `LsFiles` assertion (`:393`) follows the same directory.
- **F10 (fixed differently)** — card 8:
  - `InstallReplay` at `:204` is dropped.
  - The heddle subtest moves to `internal/heddleengine` as `TestCloneAndWire_RendersThePrimeThroughTheHeddleSeam`, which builds its own origin hub first.
  - Two uses of `internal/fabriccli` are filed as board notes: the clone subtests (D9) and the pull-warning subtest at `:469`.
- **F11** — card 5: `TestEndedSetOnOrigin` keeps only the pruned-after-fast-forward row and the done-then-pruned row. The other three rows are deleted, each named with the `TestEndedRuns` row that now holds its rule.
  The self-check added the `TestEndedRuns` row "an absent slug no history commit holds stays absent".
- **F12** — card 4: the refusal row first moves origin's records branch from a second checkout. After the refused call it asserts that `refs/remotes/origin/<records branch>` still names the old tip.
- **F13** — card 6, the `IsSeedCommit` rule: the Intent says, beside that deletion, that the deletion falsifies `stencilcommit.go`'s file comment, and that the comment drops its clause as part of the deletion.
- **F14** — card 4's ImpactSummary names both callers: `battencli`'s give-up, and `fabriccli`'s anchor verb (`anchordeps.go`).
- **F15** — card 8:
  - `plan:internal/boardengine_test#TestBoltReplayByEntry` is added under Edit.
  - The moved subtest (`:448`) is named.
  - The self-check added that its setup moves to `internal/hubforge` and `boardkit`.
- **Validation** — `lym loom validate-plan` reports `ok: true`, with only `create-new-unit` informational findings.

## Self-check

- fix-affected-set, MEDIUM: the set-aside row's `_lym/shed/neve` `LsFiles` assertion would pass vacuously. Disposition: fixed as proposed.
- fix-affected-set, LOW: literal shed paths and kit imports remain in other fabric tests that no card touches. Disposition: disputed, premise false. The rubric scopes findings to the change set, and the fork itself reports these as no finding against it.
- fix-proposal, BLOCKING: card 7's replay locks were phase locks held through the warp arm, and the reanchor would deadlock on the weft write lock. Disposition: fixed as proposed. The locks are now taken and released inside the `ActionRecordsReplay` runner.
- fix-proposal, MEDIUM: the ended-set and Finalize readers still interleaved reads with core judges. Disposition: fixed as proposed.
  - Card 5 adds `EndedSetFacts`, `FieldEndedTip`, `FieldEndedHistory` and `EndedSetNext`.
  - Card 6 adds `FieldFinalizePair`, `FieldFinalizeParent` and `FieldFinalizePrime`.
  - Cards 7 and 8 ask these fields as phases.
  - The readers keep serving part 2's flows over the same reads, as the overview now says.
- fix-proposal, LOW: the moved heddle test had no hub to clone. Disposition: fixed as proposed.
- fix-proposal, LOW: the moved `:448` subtest relied on fabricengine-only helpers. Disposition: fixed as proposed.
- fix-consistency, MEDIUM: card 9's `ReadParentTips` stayed a judge. Disposition: fixed as proposed. It is recast as `ParentTipsRule` and `ParentTipsVerdict`, with its own fields and a seam row. The field names avoid the existing `FieldParentAhead`.
- fix-consistency, LOW: the `LsFiles` assertion. Disposition: merged with fix-affected-set's MEDIUM, fixed.
- fix-consistency, LOW: the overview's "core judge" wording. Disposition: fixed as proposed.
- fix-consistency, LOW: card 3's ImpactSummary. Disposition: fixed as proposed.
- fix-claims, MEDIUM: the pull seam test's phase list repeated `origin`. Disposition: fixed as proposed. It now reads `pre_lock` then `origin`, each recorded once.
- fix-claims, MEDIUM: on a failed fetch the Bolt pull read more than today. Disposition: fixed as proposed. `FieldBoltUpstream` is read alone first, and `FieldBoltSides` only after a fetch.
- fix-claims, LOW: the pull-warning subtest's `fabriccli` use was missed. Disposition: fixed as proposed.
- fix-claims, LOW: the Bolt pull row's commits already sit on unclaimed paths. Disposition: fixed as proposed.
- fix-claims, LOW: card 6 omitted the origin reconcile's moves as a replay caller. Disposition: fixed as proposed. The `ErrReplayDirty` sentence names them too.
- fix-claims, LOW: `TestEndedRuns` lacked the no-history row. Disposition: fixed as proposed, with the row added.

Every fork returned a report.

## Disputed

None of the review's findings. The self-check disputes one fork finding, listed above.

## Deferred

None.

## Rulings

- **F1**
  - What the ruling asks: option (b), given in the added entry "Plan keeps D2 and D3 rule shape for every verb". Cards 5 to 8 and 11 recast each verb as a `runRule` flow, with phase requests for reads, action kinds for effects, a `checkFlow` table per verb and a tier1 seam test per flow shape. No verb keeps engine reads and effects with core judges.
  - Changes made:
    - Overview: the "One shape of core rule" decision replaces "Two shapes", and the "Reads that stay readers" decision is rewritten. The Card Index lines and the "core rule" wording are updated.
    - Card 5: the ended-set fields and `EndedSetNext`.
    - Card 6: the records replay as `ReplayRule`. It has the Finalize fields, the set-aside tag, pick, by-entry apply, by-entry commit and restore actions, and `OutcomeReplayDirty`. `ReplaySnapshotForTest` and the two seam rows are added, the by-entry one over a fabric-own `fakeRunLedger`.
    - Card 7: `Fabric.Pull` as `PullRule`, with its weft and warp fields, `ActionWeftPull`, `ActionRecordsReplay`, `ActionResetHard`, `ActionIndexRebuild`, `ActionReanchorCommit`, and `PullSnapshotForTest`.
    - Card 8: `BoltPullRule` and `HubPullRule`, with their fields, `ActionBoardPull` and `ActionPairPull`, snapshot-for-test helpers and seam tests.
    - Card 9: `ActionWeftPull` and `ActionResetHard` become uses of card 7's kinds, and `ReadParentTips` becomes a flow.
    - Card 11: the reconcile sweep as `ReconcileSweepRule`, with its fields, its action kinds (junction removal among them) and `ReconcileSnapshotForTest`.
  - Nothing is left undone, and nothing was flagged to the parent.
