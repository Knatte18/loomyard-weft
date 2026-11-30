```yaml
lens: coverage
outcome: reported
```

Coverage lens: whether each decision, acceptance criterion and new branch in the plan has a test row that would fail if it broke.

Findings:

1. MEDIUM. Acceptance criterion "A test per moved verb shows its printed `mutations` array unchanged" (D4, D5). No card plans such a test for any verb it moves: Pull, PullHub, Bolt.Pull/PullThenCommitWritten, Reconcile, FastForwardPair, ReturnToPreviousTransition or the replays. Card 10 goes further and deletes `internal/fabricengine_test#TestFastForwardPair_RefusalsLeavePairUnmovedWithNilError`, whose assertion `res.Mutated().Len() != 0` (internal/fabricengine/parenttips_integration_test.go:692) pins that a refusal records nothing. The verdict, the nil error and the empty record are engine code, so no core row can hold them. Evidence: cards 5, 8, 9, 10 and 12 Intents; parenttips_integration_test.go:692.

2. MEDIUM. Acceptance criterion "Each flow shape has one tier1 seam test that asserts the snapshot its phases read on a real hub" (D2, D6). Cards 5 (`CodeTipSettleRule`) and 10 (`FastForwardRule`) add new runRule flows with new fields (`FieldCodeTipTransitions`, `FieldCodeTipStatus`, `FieldFastForwardRecord`, `FieldFastForwardOrigin`). Neither plans a test of the snapshot those reads fill, in the shape of the earlier parts' `TestMerge_Snapshot` and `TestReconcileOrigin_Snapshot`. Card 5's shed test asserts bytes only. Card 10 keeps two flow tests that assert end state only. Evidence: cards 05 and 10, Tests sections.

3. MEDIUM. D13 asks that a refusal be reached by a test. Card 6 adds three new refusal sites: `withoutFinalizeEntered`'s seam refusal, `Fabric.weftEndedByOrigin`'s `refuseUnsuppliedSeams(SeamRunRecordPaths)`, and the error path through `replayWeft`/`replayBolt`/`settleUnmovedWeft`. Card 5 adds `UpstreamRunUnfinished`'s refusal. None has a row that reaches it. Card 6 names `TestRefuseUnsupplied`, which calls only the rule constructor; the prompt says that does not reach a refusal. Card 5's core row covers `CodeTipSettleRule` only, not `UpstreamRunUnfinished`. Evidence: card 06 "The seam refusal" and "Paths" paragraphs; card 05 "The upstream run" paragraph.

4. MEDIUM. D13: "A flow whose outcome rests on shed's codec has its seam test in the supplying module's package." Card 6 makes the replay's set-aside decision depend on `StatusCodec.Rows` over the pair status at `StatusFile(pair, SelfRunID)` and the prime status at `StatusFile(prime, slug)`. It then deletes the `Weft` subtests (the `finalizeRows` table) that exercised this read on a hub, and moves none of them to `internal/shedengine` over shed-written status. After card 6, nothing proves the engine reads those two paths, decodes through the seam and leaves a landed run's commits unset-aside. `TestFinalizeEntered` holds only the pure rule, and card 4's adapter rows hold only the decoder. Evidence: card 06 Tests, last paragraph.

5. MEDIUM. D5 holds every error, but cards 8 and 10 leave the mapping from a core step to the engine's error with no test. Card 8 deletes `TestPull_DirtyWarpRefusesBeforeMovingWarp`, `TestPull_NoSurvivingAnchorAborts` and `TestPull_EmptyIndexNoDrift`. After that, no test checks that `WarpPullNext`'s refuse-dirty, refuse-no-anchor and reset-with-no-index steps return `ErrWarpDirty` or `ErrNoSurvivingAnchor`, or reset, before warp moves. Card 8's claim that `ResetHard`'s guard in destroy.go still holds does not cover this: that guard returns a destructive refusal, not `ErrWarpDirty`, so a wrong mapping passes every remaining test. The same gap applies to card 10's mapping from `FastForwardVerdict` to `FastForwardResult{Refusal}` with a nil error. Evidence: card 08 "Deleted" paragraph; card 10 deletion.

6. MEDIUM. `Fabric.Pull`'s refusal with `&ErrMergeInProgress{}` when a merge record exists (pull.go `Fabric.Pull`), and its `SkipGit` early return, are in no card's judge and no row. The acceptance criterion asks for each moved verb's refusals in the tier0 core table (D2, D3, D6). Card 8's `WarpPullNext` and `JudgeUnmovedWeft` start after these checks. Evidence: card 08 Intent; internal/fabricengine/pull.go, `Fabric.Pull`.

7. MEDIUM. D12 moves of the bolt, pull and replay tests (Delivers) are deferred. Overview "Tests left to their own part" puts off `TestWorktreeSeam_Events`, which imports heddleengine and boardkit and drives `Fabric.Pull`, `Bolt.Pull`, `PullHub` and `FastForwardPair`. It also puts off `TestOneRepositorySecondMachine_AdoptPullAndReplay`, which imports boardengine, boardkit and shedrun and drives `Fabric.Pull` plus the replay. Delivers names "the D12 moves of the bolt, pull and replay tests that drive boardengine, boardkit or heddleengine" for this part. No `Added after Discussion` entry records the deferral. Evidence: 00-overview.md Shared Decisions; worktreeseam_integration_test.go and onerepository_lifecycle_integration_test.go imports (subagent inventory).

8. LOW. Delivers says "stencilcommit … in internal/fabriccore". Card 7 moves only `IsSeedCommit`. `CommitSeededStencils`' own rule (an empty path list takes no lock and runs no git) and `binaryLabel`'s unstamped-channel rule stay in the engine, and no card says why. The same goes for "boltreplay": the registry's claimant and run-ledger lookup stay, unstated. Evidence: card 07 Rules; stencilcommit.go `CommitSeededStencils`.

9. LOW. Several new error branches have no row:
   - Card 4: `StatusCodec.Rewind`'s parse-error return, and `Rows`/`Unfinished` over bytes that do not parse. `TestInstallRequiredSeams` gains valid-record rows only, although card 4 claims "accepts and refuses exactly what readRunStatusRows does".
   - Card 5: the `already equals the previous transition's` error when the commit runner commits nothing, and the wrapped rewind error.
   - Card 2: the `found false` with a non-nil error branch of `FileAtRevision`, and the error returns of `IsAncestorAt` and `PathRevisions`.

   Evidence: cards 02, 04 and 05 Tests.

10. LOW. Card 6 leaves `finalizeEntered`'s count-as-entered on a read or decode error unchanged, but no row reaches it, and the decode now goes through the new seam field. Card 7's `ClaimedAsideSlug` rows ("ledger entry, other replayer") have no row for a ledger finding with an empty entry. That case maps to `replayer/<ledger name>` only through `setAsideTag`. Its one test, the ledger-loss-naming-no-entry subtest, moves to boardengine and must keep it. Evidence: card 06 Finalize paragraph; card 07 Tests.

11. LOW, consistency. Card 5 lists `ActionCommit` with `Ref` as the code tip. `fabriccore.ActionCommit`'s comment says the kind reads Store, Path, Paths and Message only (internal/fabriccore/action.go, `ActionCommit`). So either the card breaks the closed field contract, or the card must widen that comment, and no card lists that edit.

12. LOW. Card 8 says "the file's remaining boardkit uses, if any, go the same way", which leaves a lookup to the implementer. The uses are exactly at pull_integration_test.go:88 (deleted test), 234 and 327 (`TestPull_WeftDivergedAndWarpFetchFails_PartialError`), 692 and 794. These match the card's Edit list, so the "if any" sentence should be replaced by that fact. Evidence: the grep below.

Tool calls:
- grep of `boardkit.`, stencil doc mentions and mutation checks: to map boardkit uses to tests and look for mutation-record tests, which my context lacked.
- awk of the boardkit uses per test function, plus a grep of `Mutated()` assertions in the pull, parent-tips and hub-pull tests: to find which tests hold the uses and which pin an empty mutation record.
