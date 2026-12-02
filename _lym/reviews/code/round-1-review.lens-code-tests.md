```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or changes, find the test row that would fail if it broke.

**Behaviour → the test that pins it**
- Counting-run switch: with `FABRICENGINE_TRACE2_ROOT` set, `traced`/`tracedErr` (`broadrig_test.go:56-98`) gives each call its own trace2 directory, records `LYM_FIXTURE_GIT` and restores the variables. **None**: no test runs with the variable set. Measurement tooling is not "critical" under the rubric, so this is no finding.
- With the variable unset, `traced` only makes the call: pinned implicitly, since every broad test goes through it.
- `builderCallCap = 63`: `TestEngineTests_StayWithinTheBuilderCallCap` pins the upper bound. A grep of the remaining files counts 63 hubforge/gitkit calls without `HermeticGitEnv`, so the cap equals the total.
- The `builderCalls` counter: `TestBuilderCalls`.
- Pull fast-forward and rewind refusal: `TestPull_.../PairFastForwardsBothSidesThenRefusesARewoundBranch`.
- Pull rewrite re-anchor and `ErrWarpDivergedUnpushed`: `TestPull_.../PrimeReanchorsOnARewrittenOriginAndRefusesOverUnpushedWork`.
- Push success, replay, and the rejection classes (not-fast-forward on either side, other, transport, rewound, deferred): one row each in `TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection`.
- Commit scoped per side, nothing to commit, secret refusal, and `CommitAnchoredPaths`: `TestCommit_CommitsOnlyTheNamedPathsAndRecordsEachCommit`.
- Reconcile local repair, second pass and diverged binding: `TestReconcile_.../RepairsLocalDriftAndConverges`.
- `ReconcileOrigin` judge, scope and move: `TestReconcile_.../SettlesBranchesAgainstOrigin`.
- `CloneHub` fresh, adopting, refused, reset refused and reset accepted: `TestCloneHub_BuildsAHubFromItsOriginAndReplacesAStandingOne`.
- Merge landing, landing push and prime refusal mark: `TestMerge_.../LandsThePairAndPushesOnlyTheLandingTip`.
- Merge conflict, `MergeIn`, abort and continue: `TestMerge_.../AConflictingPairIsRefusedReportedAbortedAndResolvedBeforeItLands`.
- `HandOverTips` tags, reset and mark: `TestMerge_.../HandsOverTheUnpushedTipsUnderOwnerTagsAndResetsTheParent`.
- `HandOverTips` pushing the owed tip: `TestMerge_.../PushesTheTipTheLastTransitionNamesToOrigin`.
- `TakeOverRun` lock refusals and success: `TestTakeOverRun_.../RefusesOnAHeldTeardownLockAndThenTakesTheRunOver`.
- `TakeOverRun` `ErrAnchorChange`: `TestTakeOverRun_.../RefusesAReAnchoredRecordsBranchBeforeAnyEntryIsWritten`.
- Gate containment, ownership and dirtiness: their rows in `TestDestructionGate_RefusesOrActsPerCheck`, each asserting `RefusalOf().Check`. Each fails if its check is removed.
- Gate force answering dirtiness: row `RemoveOverAnUntrackedFileGoesThroughWithForce`. It fails if force stops answering dirtiness at `destroy.go:937`.
- Gate force never answering ownership: row `ForcedRemoveOfAWorktreeTheRepositoryDoesNotRegisterAsAPairIsStillRefused`. **Effectively none** (finding 1).
- Required seams refusal: `TestRequiredSeams_RefuseAVerbBeforeItActs`.
- Lock interleavings rewired onto `traced` and the shared rig: the existing `broadlocks_test.go` tests.

**Findings**

1. MEDIUM · design · `internal/fabricengine/broadguards_test.go:161-176`
   - The row meant to pin "force answers nothing but dirtiness" would still pass if force wrongly satisfied ownership.
   - It asserts only `wantErr` plus the substring "not a linked worktree of this repo".
   - If the gate let force pass ownership, git would run in the code repo against the sidecar. That sidecar is registered in the records repo, not the code repo, so git would refuse. `remove.go:993-996` then returns the same substring with the target still standing.
   - The gate-refusal path at `remove.go:978-983` formats the refusal with `%s`, not `%w`, so `RefusalOf` cannot see it either.
   - Fix: give this row a `CheckOwnership` assertion. Either make that error wrap the refusal, or drive a verb whose ownership refusal reaches the caller as a `destructiveRefusal`.
2. LOW · design (tautological assertion) · `internal/fabricengine/broadmerge_test.go:285`
   - The expected parent tag name comes from `fabriclayout.OwnerArchiveTagName(slug, merge)`, the same helper the code under test uses (`fabriclayout/refnames.go:58-59`).
   - The name half of that assertion therefore passes by construction.
   - Fix: assert a literal built from the spec, e.g. `fabriclayout.OwnerArchiveTagPrefix + slug + "/" + merge[:12]`, the way `wantArchiveTag` does in the rig. The check that the tag points at `merge` stays as it is.

I created no throwaway repositories.

**Tool calls**
1. Diff of `testmain_test.go`, `broadflows` lines 120-200 and a teardown grep: to check whether removing the teardown stand-in drops the Remove flow's coverage.
2. Grep of `gitkit.FixtureGitEnv`, `OwnerArchiveTagName` and a per-file builder-call count: to verify the trace2 env-vars value, the tag helper behind the tautology, and the cap total.
3. Grep of `destroy.go` for the gate checks and force: to confirm which checks exist and where force is consulted.
4. Grep for "not a linked worktree of this repo": to find where the forced-remove row's message comes from.
5. Read of `remove.go:965-1003`: to see whether that message can come from paths other than the gate's ownership refusal.
