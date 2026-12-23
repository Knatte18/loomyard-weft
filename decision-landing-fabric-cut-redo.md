# Decision record: a proper test cut of the landing, fabric and git packages

## Goal

Cut the tests of five packages to a few broad flows over real git, plus the narrow tests that alone guard a critical risk:
`internal/landingshed`, `internal/pairteardown`, `internal/fabriccli`, `internal/fabriccore` and `internal/gitrepo`.
Production code stays as simple as it is or gets simpler.
This replaces the reverted first try, commit `77ef2fb2f`.

This record becomes a Sketch.
**The operator reads and approves it before anything is built from it, and it is not promoted before that.**

Critical risks, used below by letter:

- **W**: work is lost.
- **G**: a change lands without its gate or review.
- **P**: a push or remote deletion hits the wrong place.
- **U**: a pair in use is removed.

## Scope

In:

- The test files of the five packages above.
- Production code that the cut leaves without a purpose, listed in D9, and the one rule that moves, D10.
- Mentions of a deleted test in docs, pattern backgrounds, guard lists and comments.

Out:

- `internal/fabricengine`, left untouched (D6).
- The flows of `internal/loomcli` that drive real landings.
  They are cited as holding behaviour and are not changed.
- Tent code and its tests.
  `tent-out-4-sessions` and `tent-out-5-rest` remove them; this record treats them as gone.
- Any change of behaviour.

### Figures today

Measured on 2026-12-22 on commit `f760f6bab`, host `neve`.
Lines are `wc -l` over the package's own directory, and top-level tests leave out `TestMain`.
Git calls are the latest tier1 `git_calls` of `package_costs` in `lym gate report --slug revert-landing-fabric-cut`.
Each part measures its own before figures again, since the tent tasks land first.

| Package | Production lines | Test lines | Top-level tests | Tier1 git calls |
|---|---|---|---|---|
| `internal/landingshed` | 12,840 | 16,369 | 135 | 1,073 |
| `internal/pairteardown` | 4,633 | 6,615 | 45 | 1,906 |
| `internal/fabriccli` | 5,212 | 7,687 | 37 | 2,733 |
| `internal/fabricengine` | 34,112 | 5,270 | 30 | 4,819 |
| `internal/fabriccore` | 15,525 | 13,014 | 147 | 0 |
| `internal/gitrepo` | 8,984 | 9,236 | 78 | 3,282 |

### Expected direction

The test-line figures are estimates from reading the files, uncertain by about a quarter.
They are not goals.

| Package | Test lines | Git calls | Production lines |
|---|---|---|---|
| `internal/landingshed` | down, to about 10,000 | not up | about level: D10 adds a few, D9 removes a few |
| `internal/pairteardown` | down, to about 4,000 | down | down a few |
| `internal/fabriccli` | down, to about 3,500 | down | unchanged |
| `internal/fabricengine` | unchanged | unchanged | down one line, from D9 |
| `internal/fabriccore` | down, to about 8,500 | stays 0 | down a few |
| `internal/gitrepo` | down, to about 6,000 | down | down about 100 |

## Decisions

### D1 — Delete first, extract almost nothing

Each part extends existing broad tests, deletes the narrow tests in the same part, and leaves production code alone.
Exactly one rule moves into a pure function (D10).
Code that reads, checks and stops stays straight code.
No part adds a facts struct, a step enum, or a loop in which a function names the next read.

Rationale: this is what separates the three good cuts from the first try.
Figures are from `git show --numstat`; functions counted are new top-level production functions.

| Commit | Net test lines | Net production lines | New functions |
|---|---|---|---|
| `04c5428c0` loom, plan | −9,809 | +166 | 3 |
| `1c56e8f40` shed | −12,467 | +1,336 | 32 |
| `302bda682` webster | −9,098 | +2,089 | 56 |
| `77ef2fb2f` first try here | +3,644 | +6,164 | 123 |

- The good cuts dropped assertions that nothing else held:
  wording, past findings, re-checks of a lower package, and rows past one per branch.
  The first try kept every test that a row or flow did not hold in full, so it deleted three test files, 174 lines.
- The good cuts removed most of their lines by trimming tables in files that stayed.
- The first try built new rigs and flows beside the old ones and postponed the deletion.
  Its git calls went up in every package that makes any.
- `302bda682`, which extracted the most of the three, also grew production the most.

### D2 — The standard for keeping a narrow test

A narrow test or row stays only when it alone guards W, G, P or U.
Every other one goes.
That holds also when an assertion about call order, wording, a log line, an envelope or a flag goes with it unreplaced.

- A kept table holds one row per outcome that guards a risk.
  Rows that vary wording, order or an unrelated input go.
- Repository guards stay: source scans, import allowlists and `//lym:guard` tests.
- A heap bound another task requires stays, such as `TestObjectStore_ReleaseReturnsPackIndexMemory`
  from `lym-long-lived-heap-cut`.
- Parsers of files an agent writes, and pure rule tables under about 100 lines that need no fake, may stay; they cost little.
- A pure rule of `internal/fabriccore` that no other test in the repository reaches keeps one table with a row per outcome,
  since `PATTERN-fabric-core` has rules tested there.
  A test of these packages counts as reaching a rule only when D3 to D8 keep it.
- A writer who finds that a test listed for deletion alone guards W, G, P or U keeps it,
  and names it and the risk in the change description.

Only the bullets above extend the kept lists of D3 to D8.

Bound: after the cut, a changed wording, call order, log line or flag default in these packages can land unseen by a test.
A break of W, G, P or U is meant not to; the review of each deletion against this standard is what holds that.

Rationale: the first try's stricter standard is why nearly every narrow test stayed.

### D3 — `internal/landingshed`

**Broad test.** `TestFinalize_OverRealHub` is extended; no second flow is written.
It already lands over a real hub with a real lock store, but with no gate and no upstream.
It gains these steps on the same hub, with a real shell command as the gate, run through the real verify code:

1. A gate that fails lands nothing.
   The command prints a failed tier summary, as `internal/loomcli`'s bisection flow does,
   so the run reaches the halt for a spent fixer and not the halt for a gate that judged no code.
   The fixer cap stays at zero, so no fixer session is stood in for.
2. A gate that passes but leaves the tree dirty lands nothing.
3. A parent that moves while the run merges without the lock is merged again under it.
   The gate runs over a tree that holds the parent's new commit, and only that tree lands.
   The test moves the parent from a wrapper that then calls the real seam.
4. A parent ahead of its upstream, and one diverged from it, stops the landing before any merge into the parent.
   The step asserts that the parent's head is unchanged.
   It sets the parent's upstream, which the flow unsets at its start, and undoes both states after it.
   For a diverged parent, the pass without the lock first merges the upstream tip into the task branch.
   The step therefore runs on a task pair no later step lands,
   or resets that task branch to its earlier tip as it undoes the parent's states.
5. Ignored leftovers of a directory the parent deleted are removed, also on a resume after a stop.
   A file no rule ignores and a nested repository stay.
   The directory is committed before the first pair is added, so both pairs hold it.

Step 5 replaces `TestFinalize_RemovesIgnoredLeftoversOfADeletedDirectory`, whose eight cases each build a hub of their own.
That pays for steps 1 to 4: measured alone, that test makes 654 git calls and `TestFinalize_OverRealHub` 467.

The queue, bisection, pull-request landing and owed-push paths already run over real hubs in `internal/loomcli`:
`TestFinalizeQueue_RunsLandOverOneHub` and `TestLocalLanding_FlowOverOneHub`.

**Kept beside it**, trimmed to rows that guard a risk:

| Test | Risk |
|---|---|
| `TestFinalize_GateAndFixer`: baseline of the fixer's change, caps, fix review ends, accepted head, spent halt | G |
| `TestFinalizeVerify_DirtyTreeHalts`, `TestFinalizeVerify_RetryMergeInIsBracketedAgain`, `TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock`, `TestFinalize_MergesWithNoLockAndGatesUnderTheLock`, `TestFinalize_MergeJudgement`, each only for what steps 1 to 3 do not reach | G |
| `TestFinalize_NarrowsTheGateToTheDiff`, taking the beam and unreadable-config rows of `TestFinalize_ChangeTrustsNarrowing` | G |
| `TestVerifyGate_RealVerifytreeScenario`, and one table of verify results: pass, fail, crash, dirty | G |
| `TestFinalize_LockFirstAndFastForward`: a parent mid-merge, and one that is no longer a fast-forward | P, W |
| `TestFinalize_StuckReasons`: merge error, dirty guard, resolver stuck, no removal advice once the parent holds the work | W, U |
| `TestFinalize_OwnerChecks`, `TestFinalize_LandCheck`, `TestFinalize_HeadReadFailureFailsAWiredLanding` | P, U |
| `TestFinalize_LockRecheckAndLanding`: lock released after every stop, recheck before landing | G |
| `TestFinalize_AutorunFiles`, `TestFinalize_LymDirsOutsideTheAnchor` | G |
| `TestFinalize_LandingRecordAndIndexRow`: kept tip and lost-commit search | W |
| `TestFinalize_PullRequest`, `TestFinalize_AGitHubLandingWaitsForTheParentsPushBeforeTheLock` | P, G |
| The pure batch tables: member may land, member stands, batch gate judgement, bisection, queue action, prefix landing, join, leader, the fixer-change rows of the lead decision, overlap | G, W |
| `TestParentGuard_EnsureTakesFreeLockAndWaitsBehindAnother`, `TestParentMergeTip`, the parked merge of `TestPreMerge_ClearsOwnParkedMergeIn` | G, P, W |
| `TestPRReview_Wait` and `TestPRReview_Call`: merged at another or ungated head, dirty trees, foreign heads, gate failures, failed push | G, W, P |
| `TestPRReview_ReEntryPastAnEndedReviewGatesTheHeadBeforeAnyPush`; the tree dirtied at the stop in `TestPRReview_Session` | G, W |
| `TestFixerRun_Outcomes`: spent, timeout, hang or death after a failed gate, dirty, gate halt, pushed or deleted remote | G, W |
| `TestAcceptFixReview`, `TestFixCap_Exceeded` | G |
| `TestReplaceBeamDescription`: text left standing and put back; `TestDraftBeamDescription`: existing text refused | W |

Kept under D2 as cheap tables and guards: `TestResolvePullRequest`, `TestGateHaltKind`, `TestHandsBack`,
the two report parsers, config defaults and invalid keys, and `TestToldGeometryInvariant_AllowlistOnly`.

**Goes with nothing in its place:** merge, mark and push order; message composition and its errors; flaky-failure texts;
wait marks; gather timing and row medians; queue upkeep order; hand-off and record tables;
session start and wake intervals; description prompts, reviewer seat and gate entry; fixer seat table;
config accessors; commit status; head-ahead wording; branch-point and merge-record codecs.

Rationale: nearly all of the package's tests run at tier0 over fakes, so deleting them saves lines, not git calls.
The one flow that already lands for real is the cheapest place to add a real gate.

### D4 — `internal/pairteardown`

**Broad tests.** The existing tier2 flows are extended on the hubs they already build:

- `TestRun_RemovalsEndTheSessionAndRemoveThePair` also asserts, for a landed pair, that the claim is done
  and that the ledger entry and account row are gone.
  It also deletes a cancelled run record and keeps a running one, each written under a slug of its own.
- `TestRun_RefusalsLeaveTheSessionAndStrandsLive` also refuses for a live strand when the caller refuses a busy pair,
  for a run lock that stays held, and for a landing still owed.
- `TestEndSession_LoopHandOverAndGoneWorktree` also asserts the teardown's mark in the loop's pid file.

**Kept as they are**, over real git:

- `TestHandOverOwnedElsewhere`, `TestPushRun_StopsShortOfAHeldRecordsCommit`, `TestPushRun_HandsOverOnATakeover` (P, G, W).
- `TestRemoveOrphanPair`, `TestRemovalsOfAReviewPair`, `TestRemoveBenchPairs` (W, U, P).
- `TestReadRunPulled`, `TestHubSeamOptions` (P, G).

**Kept, trimmed to rows that guard a risk:**

- `TestTeardown_CallSequence`: standing landing; busy, survivor and held-lock stops; skip readings;
  a refused snapshot and a failed step after it (G, U, W).
  Its claim rows become one table over `settleClaim`, which is already pure, with no change to production.
- `TestEndForCancel`, `TestEndBeforeSessionDown`, `TestLoopTeardown_LockMarkAndRunLockWait`, `TestHoldRecordsWriteLocks`,
  `TestRegisteredBattenAlive_ReadsADobbyDrivenRun`, `TestAllAtQuestion`, `TestRunLockHolderPasses`,
  `TestAwaitRunLockOrPass` and `TestTeardown_OriginSeams` (U, G, W).
- `TestCancelUnderWay`, trimmed to `NoRecordAndNoLockIsNotUnderWay`, `FinishedIntentIsNotUnderWay`
  and `UnfinishedIntentIsUnderWay` (U).
  A cancel wrongly read as under way makes a run dobby drives between two passes read as not alive.
  After its Finalize is done, that skips the busy refusal.
  `TestRegisteredBattenAlive_ReadsADobbyDrivenRun` scripts that reading, so it does not hold this.
- `TestReadRun`: parked and past-the-parent-merge rows, which `PATTERN-run-fsm` says it holds (G, U).
- `TestClaimReads`: a stuck against a done Finalize (U).
- `TestRemovePair_ClearStray`: the refused removal (W).
- `TestBattenFollowUp`: never cancel a run at its landing (G).
- `TestSubjectRuns` (U), `TestMachineNamesOf` (P), `TestReadRun_RowNamesMatchTheBattenRecipe` and both enforcement tests.

**Goes:**

- Into the flows or the claim table: `TestRemovalSeams`, `TestRemovePair_DropsTheRemovedPairsAccountRow`,
  `TestSettleClaim_DraftEntryOfFinalizeLessRun`.
- With nothing in its place: `TestRemoveThrough_HandsTheRequestToTheOriginRemoval`,
  `TestSettleBoardClaim_RunningBattenRecordWayForward`, `TestCloseOpenPullRequest`,
  `TestLiveStrandGUIDs`, `TestSessionsOfOtherPairs`, `TestLogArchive`, `TestReadRun_ListingAndCache`,
  `TestNewReadsAnAgentRunAtAQuestion`, `TestProbeQuietSeesTheGoDriverLock`,
  `TestDropPairRunMail_InstalledDropper`,
  and every order, warning and ledger row of `TestTeardown_CallSequence`,
  bar the ledger row the removal flow replaces (D11).
  A lost drop of run mail leaves stale mail, which is none of W, G, P or U.
  The flow cannot show the drop, since the package's tests install no dropper but that test's fakes.

Rationale: the flows already build the hubs, so assertions there cost few calls, and deleting tier1 tests lowers tier1 calls.
The fakes under the kept rows stay, since a live process, a hung lock and a spent wait
cannot be provoked cheaply for every stop.

### D5 — `internal/fabriccli`

**Broad tests**, all existing:

- `TestCommand_PushAndSyncFlow` becomes the add, push and sync flow on one hub.
  It takes the `--parent` assertion and the adoption of a live pair from origin.
  It also takes two steps of `TestCommand_AdoptRemoteWeftScenario`,
  `CheckoutRefusesUnreachableOrigin` and `ReconcileRefusesUnreachableOrigin` (W).
  With the records origin unreachable, each verb refuses and leaves no local records branch.
  Both stay, since checkout stops at a probe of its own, before the function reconcile relies on, `resolveWeftBranch`.
  Each step restores the origin's URL after it.
- `TestCommand_Anchor` keeps the pair move and the second clone.
- `TestCommand_CleanupRemoveScenario` keeps the unreachable-GitHub, open-pull-request and origin-only steps.
- `TestCommand_RemoveScenario` keeps the refusal of an owed landing and the dropped landing.
- `TestCommand_CloneFlow` keeps the whole clone and one reconcile step.

**Kept, trimmed:**

| Test | Risk |
|---|---|
| `TestChangeAnchor`: the refusal table, foreign owner, a standing record starts no dobby | U |
| `TestSandboxedRoleGuard`, without its tent, help and no-parent rows | P |
| `TestRemover`: owned elsewhere drops the remote removal, a failed reconcile runs no teardown, busy pair refused | P, W, U |
| `TestReconcileForRemove_FailsWhenTheRecordsRepositoryIsMissing`, `TestMergedPRAt`, `TestSameRepoHeads` | W |
| `TestAcquireBranchLock_WritesTheLandingsAStandingMarkOwes`, `TestInProcessPassOf`, `TestLiveUnsparedChild` | W |
| `TestCommand_PullHub`: the wait for the landing's lock | G |
| `TestCommand_HubWithoutItsBoltNamesTheResetClone`: one hub, comparing the reset's tagged tree | W |
| `TestInstallRequiredSeams`: the unfinished-run seam | U |
| `TestHibernateEndedPhases_AreTheEnginesTerminalPhases` | guard over another package's list |

**Goes:** `TestCommand_AddAndReconcileOverOneHub`, the rest of `TestCommand_AdoptRemoteWeftScenario`,
`TestCommand_CleanHubScenario`, `TestCommand_MergeScenario`,
`TestCommand_APairWithNoRecordsSiblingIsIncompleteAndRemovable`,
the argument-arity, help, early-refusal, envelope, remove-field, verb-decision and hibernation-liveness tests,
`TestStartDobbiesThroughBeamStart`, and the steps of the flows above that are not named as kept.
`TestCommand_MergeScenario`'s refusal of `merge-stage` with no conflict goes unreplaced.

Rationale: `internal/fabricengine`'s broad flows hold add, checkout, removal, prune, push classes, merge and clone behaviour,
and `internal/fabriccore` holds the refusals.
Neither holds the refusal of checkout and reconcile to fork a records branch while origin is unreachable,
so this package's push flow does.
What is left for this package is its own wiring and the few guards it owns.
The anchor refusals do not move into the core: each is read, check, stop.

### D6 — `internal/fabricengine` is left untouched

Rationale: it was cut the same way before, holds broad flows and source scans, and is held by a cap on its builder calls.
Its flows are what the deletions in D5 and D7 rest on, so thinning them at the same time would remove the ground under both.
The one edit there is the assignment D9 removes.

### D7 — `internal/fabriccore`

No broad test is added: the flows of `internal/fabricengine` run these rules over real git.
The cut is within the tier0 tables:

- Rows that only pin which read is asked first go, except where the order is the guard:
  tag before delete, lock before read, probe before removal.
- Where a flow table and a verdict table run the same snapshots, one table asserts both.
- Wording is asserted only for a way forward that tells the operator to discard or force something.
- Walk drivers that differ only in names become one shared helper of the package.

**Kept, trimmed to rows that guard a risk:**

| Tests | Risk |
|---|---|
| `TestMergeLifecycleFlows`, `TestMergeFlows`, `TestJudgeMidMerge`, `TestMergeSourceAndSync`, `TestConcludeRules`, `TestHandOverFlows`, `TestCommitGuard`, `TestIntegrateRules`, `TestDecideCodeMove`, `TestOnlyTips`, `TestCommitsPastMergedHead`, `TestJudgeMergeInOnly`, `TestSkippedPath`, and the rows of `TestFastForwardAndParentTips` that reset code | G, W, P |
| `TestRefuseRemoval`, `TestRemoval`, `TestSiblingDirtPathspec`, `TestTeardownChild`, `TestSettleGonePair`, `TestTeardownLockRules`, `TestCleanupSweep`, `TestPruneEntries`, `TestRemoteWarpSweep`, `TestDropLocalActsOn`, `TestRemoteLeftover`, `TestDecideDetachRestore`, `TestDiscardFlows`, `TestEndedTeardowns`, `TestOwnerArchiveRules` | U, W, P |
| `TestBoltSquashRule`, `TestPlanBoltSquash`, `TestCheckSquashedChain`, `TestChainFoldsDay`, `TestEffectiveDays`, `TestRealignVerdict`, `TestClassifyRewrite`, `TestFirstUnreached`, `TestDecideRemoteReset`, `TestSeedPushMayHaveLanded`, `TestJudgeUnansweredSeedPush`, `TestMoveVerdict`, `TestJudgeBoltWrittenPaths`, `TestFilterWeftPathspec`, `TestIsPushOwed`, `TestDirtyPathsOnFastForward`, `TestWaitOnPushLockAgain` | W, P |
| `TestPullFlow`, `TestBoltAndHubPullFlows`, `TestReplayFlow`, `TestReplayClassification`, `TestPushSide`, `TestJudgeTakeover`, `TestTakeOverFlows`, `TestTakeoverLockRefusal`, `TestAnchorChangeFlow`, `TestAnchorMoveRules`, `TestOriginJudge`, `TestEndedRuns` | W, P, U |
| `TestCloneRules`, `TestResolveEffectiveWarpURL`, `TestLiveWorktreeOnBranch`, `TestAddRollback`, the stops of `TestAddFlow`, the unwiring rows of `TestJunctionRules` | W, P, U |
| The refused-push rows of `TestFailedPushFilters`; one row per discarding way forward in `TestFailedPushWayForward` | W |
| `TestRefuseUnsupplied`, the import and leaf guards | guards |

**Cut to one row per outcome:** commit, checkout, records-side landing, reconcile, clone flow, records layout and reads,
origin targets, housekeeping, trailer, correspondence, pair branch, tree anchor, exclude lines and `TestPrimaryWeftBranch`.

**Kept as one table with a row per outcome, under D2's rule for an otherwise unreached rule:**
`CleanReason`, `CodeTipSettleVerdict`, `CodeTipFromTransition`, `HeadAnswerKept`, `JudgePairHealth`, `JudgePairSync`,
`ScanFailurePollution`, `StaleBeamWorkspaces`, `RemoteOnly`, `MarkBeamVerdict`, `NewPairAnchor`, `DescribePushLockHolder`,
`NewestLandingOf`, `LandingShortSHAsByRun` and `FailedTeardownSteps`.
All but `CodeTipFromTransition` had 0% tier1 coverage from the `internal/fabricengine` tests
and from the `internal/fabriccli` tests D5 keeps, run before their trimming.
Of those tests, only `TestInstallRequiredSeams` reaches `CodeTipFromTransition`, in a step D5 trims away.
The tests over real git that D4 keeps as they are reach none of the list.
No other package's tests were measured; the list stands whatever they reach.

**Goes:** name sets, refusal text, clone checks, `ReadOriginForVerdict`, `CodeTipReadKept`, `TakeoverSlugs`,
junction health, hub workspace layout, the other landing listings, the parent and adopt preflight refusals
and the other teardown result texts.
`RefuseAddParent` is then reached by the `--parent` assertion D5 keeps,
and `CodeTipReadKept` and `TakeoverSlugs` by the tests of `internal/pairteardown` that D4 keeps as they are.

Rationale: the tests are tables already, so the lines sit in repeated snapshots, order rows and spelled-out action lists.

### D8 — `internal/gitrepo`

**Broad tests**, grown from existing ones while the per-operation files are deleted:

| Flow | Base | Shares one built history or clone for |
|---|---|---|
| Reads | `TestGitReads` | history, first-parent, report, blob, ancestry, URL, refspec and config reads |
| Local writes | `TestMergePrimitives` | commits, staging, merges, cherry-picks, resets, reflog expiry |
| Push and fetch | `TestPush` | rebase-free, branch, leased, round, destination and tag pushes; fetch, prune, pull |
| Remote-refs lock | the lock tests' published clone | hold, waiting fetch, waiting push, concurrent use |
| Parity | `TestParity` | linked worktree, unborn head, repack between write and read |
| Tree stream | `TestWorktreeTarAndExcludePatterns` | tar, pack, excludes, worktree changes |

**Rows that must survive the folding:**

- W: commits with paths already staged or mid-merge; cherry-pick over a dirty file; a reset that keeps dirty files;
  reflog expiry; stale and empty leases on branch and tag deletion;
  a failed ref in a push round never reports success; a diverged pull leaves the branch; a fetch leaves local tags.
- P: every destination row of `TestPushRebaseFree_ADefaultPushGoesToTheRemoteTheSettingsPick`; two refs with the same tail.
- G: several merge heads; the tree the gate is sent is the real tree.
- U: which worktree has a branch checked out, linked worktrees included.

**Kept beside the flows:** `TestValidSHA`, `TestRefNamespace`, the two tier0 retry tables, the source scans, and
`TestHoldRemoteRefs_PassesTheHostWaitAndPauseGateBeforeTheLockAndSleepsNeitherUnderIt`,
which two entries in `cmd/lym/testonlycode_linux_test.go` give as their reason.
The invalid-argument tests become one tier0 table.
`TestGoGit_StandaloneRepo`, `TestMixedBackend_RepackBetweenCommitAndRead`, `TestUpstreamSHA` and `TestRemoteFetchRefspecs`
are named in docs or patterns: each keeps its name, or its mention changes in the same part.

**Goes:** `TestCurrentSHA`, `TestMergeResolveSHA`, `TestLandedPush_LeavesTraceLine`,
`TestPlainPushPrimitives_ExhaustedRetryWrapsSentinelAndNeverRebases`, cache-count steps,
and the tests of the dead push code in D9.

Rationale: about 260 repositories are built today, most for one assertion, and each costs git calls.

### D9 — Production code that goes

- `internal/gitrepo`: `Push`, `PushCoalesced`, `pushWithRebaseRetry`, `ErrPullRebaseFailed` and its error type.
  A search of `internal`, `cmd` and `tools` finds no caller outside the package's tests;
  every production push goes through `PushRebaseFree` or the branch and leased pushes.
  Test fixtures that call `Push` to publish a commit call `PushRebaseFree` instead.
  `rebaseRetryTriggers`, `PushLockPath` and `HasUnpushed` stay, since production uses them.
  The entry `pushWithRebaseRetry` in `cmd/lym/gitrepoboundary_test.go` goes with it.
- `internal/gitrepo`: the `pushSleep` field, with the exhausted-retry test, its one user.
- `internal/fabriccore`: the field `CodeHasOrigin`, set in `internal/fabricengine/pairbranch.go` and never read,
  and the field `SeedDropped`,
  set in `internal/fabriccore/replay.go` and read only by `internal/fabriccore/replay_test.go`.
  The assignment of `SeedDropped` goes with the field, and `Dropped` still takes the seed commits.
- `internal/landingshed`: `queueUpkeepOrder` and its step type, a list walked by a switch, become two calls in a row.
  A comment there keeps the reason for the order.
  No test holds the order afterwards; reversed, it would lose a dead run's queue outcome, not its landing,
  since the backstop writes the landing first.
- `internal/pairteardown`: the `pairRemover` interface, which has one implementation, once its fake is gone.

Other injected fields stay, since kept tests use them.
That includes `spawnPairPush` in `internal/fabriccli`:
the package's `TestMain` replaces it, because an add would otherwise fork the test binary as a pusher.

Rationale: each of these exists for a test that goes, or for nothing.

### D10 — The one rule that moves, and one that stays

**Moves:** the choice of which changed config keys Finalize's notice names, now inside `configChangeNotice`.
It becomes `namedConfigKeys` in `internal/landingshed`, over the keys `configengine.ChangedKeys` returns.
It goes in a file other than `internal/landingshed/finalize.go`, which may only shrink under `PATTERN-file-length`.
That file then falls below its entry in `cmd/lym/filelength_test.go`, so L5 lowers the entry to its new length.
Its outcomes: named; a beam key the worktree owns; an autonomy cell;
an account key, left out for a beam and named for a task; a key only the beam added.
It has several outcomes over plain values, and today each is tested by running a whole faked landing.
`TestFinalize_ConfigChangeNotice`, about 220 lines, becomes a table of about 50.
`TestFinalize_OverRealHub` already asserts the notice itself over real git.
Production grows by about ten lines for the file, the signature and the comment; that is the only planned growth in the cut.

Before, inside the loop over files:

```go
for _, key := range keys {
	ownKey := module == beamsetting.Module && (slices.Contains(unnamedBeamKeys, key.Key) ||
		key.Key == beamsetting.AutonomyCellsKey || strings.HasPrefix(key.Key, beamsetting.AutonomyCellsKey+"."))
	if ownKey || beamLanding && key.Base == configengine.AbsentValue && key.Parent == configengine.AbsentValue {
		continue
	}
	named = append(named, fmt.Sprintf("%s.%s: base %s, tip %s, parent %s", module, key.Key, key.Base, key.Tip, key.Parent))
}
```

After; the reads, the wording and the loop over files stay where they are:

```go
for _, key := range namedConfigKeys(module, keys, beamLanding) {
	named = append(named, fmt.Sprintf("%s.%s: base %s, tip %s, parent %s", module, key.Key, key.Base, key.Tip, key.Parent))
}
```

**Stays:** `syncParent`, straight code of read, check and stop:

```go
state, err := parent.MidMerge()
if err != nil {
	return "", fmt.Errorf("... read the merge state ...: %w", err)
}
if state.Kind != fabriclayout.MidMergeNone {
	return "a merge is in progress in the parent pair ...", nil
}
checkout, dirty, err := parent.CodeDirtyPaths()
// ... check, stop, then the next read
```

The first try turned it into this, plus a facts struct, a step enum and a second function of the same length:

```go
for {
	verdict := landingcore.ParentSync(facts)
	// ... return on a stop
	switch verdict.Next {
	case landingcore.StepReadParentMidMerge:
		// ... read, copy into facts
	case landingcore.StepReadParentDirty:
		// ... read, copy into facts
	}
	facts.Last = verdict.Next
}
```

Its stops are held by step 4 of D3, the dirty-parent step the flow has today,
and the two kept rows of `TestFinalize_LockFirstAndFastForward`.

Rationale: no other rule in these packages both has several outcomes and would shrink its tests by more than it adds.
The rules that are pure already need better tables, not a new home.

### D11 — Parts, size and order

The operator approves this record first.
The hub orch then promotes the Sketch on the operator's word, with these parts and waits.

Every part is one `darn` task; none needs a plan of its own.
The design is settled per test here.
A part leaves its package only for the one-line edits D9 names, stale mentions,
and the lowered entry in `cmd/lym/filelength_test.go` of a file it shrinks.

| Part | Content | After |
|---|---|---|
| G1 | gitrepo: dead push code, `pushSleep`, their tests, fixtures onto `PushRebaseFree`; shared fixtures to a helper file | — |
| G2 | gitrepo: reads, parity, object store, tree stream | G1 |
| G3 | gitrepo: local writes, push and fetch, lock | G2 |
| C1 | fabriccore: shared helpers and one walk driver to a helper file; add, commit, checkout, clone, reconcile, records layout, warp binding, housekeeping, health and the other small tables; the two fields D9 names | — |
| C2 | fabriccore: push, pull, replay, Bolt, failed-push record, origin judge and targets, ended runs, records reads | C1 |
| C3 | fabriccore: merge, landing, removal, teardown, takeover, anchor | C1 |
| F1 | fabriccli: tier0 tests | — |
| F2 | fabriccli: hub flows | F1 |
| T1 | pairteardown: the three tier2 flows and the narrow tests they replace, with the row `SuccessfulRemovalDropsThePairsLedgerEntry` of `TestTeardown_CallSequence` | — |
| T2 | pairteardown: the tables over fakes, with the rest of `TestTeardown_CallSequence`; `TestCancelUnderWay`; `TestDropPairRunMail_InstalledDropper`; the claim table; the `pairRemover` interface with `TestRemoveThrough_HandsTheRequestToTheOriginRemoval` | T1 |
| L1 | landingshed: shared fixtures to a helper file; the real-gate steps and leftovers in `TestFinalize_OverRealHub`; the rows those steps replace in the tests listed below; every Finalize, pre-merge and commit-status test no later part names | — |
| L2 | landingshed: gate, verify, fixer, fix review, realign | L1 |
| L3 | landingshed: batch, queue, gather, join, pre-verify, parent lock; `queueUpkeepOrder` and its step type with their order test | L2 |
| L4 | landingshed: pull-request landing and PR-Review | L2 |
| L5 | landingshed: descriptions, config, config notice (D10) | L1 |

- L1 takes the rows D3's steps 1 to 3 replace in `TestFinalizeVerify_DirtyTreeHalts`,
  `TestFinalizeVerify_RetryMergeInIsBracketedAgain`, `TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock`,
  `TestFinalize_MergesWithNoLockAndGatesUnderTheLock` and `TestFinalize_MergeJudgement`.
  L2 and L3 take what L1 leaves of those tests.
- The packages do not wait on each other, so the first part of each may run at the same time.
- C2 with C3, L3 with L4, and L5 with any of L2 to L4 may run at the same time.
  The others run in order, since they edit the same files or fixtures.
- G1 is the smallest part, so it also serves as the first look at the style.
- No part starts before `tent-out-5-rest` has landed.
- The gitrepo parts also wait for `lym-long-lived-heap-cut`, which changes `internal/gitrepo/gogit_test.go`.
- L1 also waits for `landing-solo-paths-and-outage` and `beam-ready-own-squash-merge`,
  which change how Finalize batches, waits and closes, and so the tests these parts trim.
- Each part deletes what its broad test replaces in the same landing.
  A part that adds a step and leaves the narrow test for later is not done.

### D12 — Each part shows its figures

Each part states in its change description, for the package it cuts, before and after:
production lines, test lines, top-level tests and tier1 git calls.
The git calls, before and after alike, are the package's `package_costs` row
of `lym gate report --slug <the part's slug>`,
read after a whole-package `lym gate test ./internal/<package> --no-carry --tier 1` run in the part's own worktree.
The before run comes ahead of the part's first edit.
Without `--slug` the row is the newest run of any worktree on the hub.
The run carries no `-run` filter, since a filtered run records no cost.
It executes every tier1 test of the package afresh.
The row counts only when its `measured` time is, to the second, the `start` of that run in the report's `tier_runs`.
T1 and T2 state the tier2 row of `internal/pairteardown` as well, which covers all its tiers up to tier2.
They read it the same way, after a `--tier 2` run of the package.

- A part whose package ends with more test lines, or more git calls in a row it states, does not land as it is.
  The writer cuts further.
  When that cannot be reached, the part is given up with its reason, the package stays as it was,
  and the later parts of that package go back to the operator.
- A part that adds net production lines gives the reason.
  Only L5 is expected to.
- No part states a rise with `lym gate baseline raise` for git calls.

Rationale: the first try measured only at its end, when its figures had already gone the wrong way.

### Added after Discussion (parent, 2026-12-23): Approved; every part also waits for the fault study

Decision: The operator approved this record on 2026-12-23, so it may be split now. Beside the waits D11 gives, the first part of each package also waits for the board task test-cut-fault-study. If its verdict asks for a change to D2, the parts are changed before they are released. The operator approves the split before it is filed.

Rationale: test-cut-fault-study puts small faults into the packages cut earlier and judges whether the standard in D2 is safe to use for this cut.

### Added after Discussion (operator, 2026-12-23): Ten parts in place of fifteen

Decision: The split has ten darn parts. gitrepo: G1 with G2, then G3. fabriccore: C1, then C2 with C3. fabriccli: F1, then F2. pairteardown: T1 with T2, one part. landingshed: L1, then L2 with L3, then L4 with L5. A merged part holds the content and the waits D11 gives each part in it, and the parts of one package run in the order given here. This replaces the count, the pairing and the within-package order of D11, and any rule of D12 that rests on them. Every other decision stands.

Rationale: The operator chose ten parts on 2026-12-23. Parts of one package must run in series, so fewer parts save five runs, while no review weighs more than about 3,400 net deleted lines.

## Constraints

- `PATTERN-test-stand-ins`: no new fake, recording or imitation of git, a hub or another module.
  Fakes that exist stay only under kept tests.
- `PATTERN-research-preamble`: a part that removes a standing fake updates the outcome
  in `docs/research/no-fake-other-modules.md` and its entry in `docs/research/README.md`.
- `PATTERN-fabric-core`: fabric's rules stay tested in `internal/fabriccore` at tier0,
  and `internal/fabricengine` gets no narrow test.
- `PATTERN-loom-core`: landing rules are tested in `internal/landingshed`,
  so the real-gate steps go there and not into `internal/loomcli`.
- `PATTERN-test-speed`: new behaviour is a step or row of an existing test; every file's tests name one tier.
- `PATTERN-landing`, `PATTERN-pair-remote` and `PATTERN-gitrepo-client-boundary` keep their meaning;
  no entry is added, changed or removed.
- `PATTERN-test-only-code`: a production function whose last caller is a deleted test goes in the same part.
- Tests that pattern backgrounds name keep their names and what the background says they hold:
  `TestReadRun`, `TestPushRun_HandsOverOnATakeover`, `TestFinalize_PullRequest`, `TestPlanBoltSquash`,
  `TestCheckSquashedChain`, `TestBoltSquashRule`, `TestRealignVerdict` and `TestPrimaryWeftBranch`.
- A run may run `lym gate test` on the named package `internal/pairteardown` at tier2, never the whole tier.

## Auto-mode assumptions

- The operator's words that every other narrow test may go cover the deletions with nothing in their place in D3 to D8.
- Moving assertions of `internal/pairteardown` from tier1 to a tier2 flow is acceptable: both run at every landing.
- Keeping existing fakes under kept critical rows is within the entry's ban on imitated behaviour,
  since that bars replacing real tests with fakes.

## Open risks

- The verdicts come from reading the tests and flows, not from trial deletion;
  only the unreached rules of `internal/fabriccore` rest on coverage.
  D2's keep clause is what catches a wrong one.
- The test-line estimates may be off by a quarter.
- `beam-ready-own-squash-merge` or `landing-solo-paths-and-outage` may add tests that these lists do not name.
  D2 decides those.

## Acceptance criteria

- Review: the part adds no facts struct, step enum or read-naming loop,
  and moves no rule into a pure function except the config-notice rule (D1).
- Review: each narrow test a part of `internal/landingshed` leaves in the files it owns is on D3's kept list,
  or is named in the change description with its risk or with the D2 bullet it stays under (D2, D3).
- Review: each narrow test a part of `internal/pairteardown` leaves in the files it owns is on D4's kept list,
  or is named in the change description with its risk or with the D2 bullet it stays under (D2, D4).
- Review: each narrow test a part of `internal/fabriccli` leaves in the files it owns is on D5's kept list,
  or is named in the change description with its risk or with the D2 bullet it stays under (D2, D5).
- Review: each narrow test a part of `internal/fabriccore` leaves in the files it owns is on D7's kept list,
  or is named in the change description with its risk or with the D2 bullet it stays under (D2, D7).
- Review: each narrow test a part of `internal/gitrepo` leaves in the files it owns is on D8's kept list,
  or is named in the change description with its risk or with the D2 bullet it stays under (D2, D8).
- Review: the narrow tests a broad step replaces are gone in the same landing as the step,
  and the part holds the content and waits D11 gives it (D1, D11).
- `TestFinalize_OverRealHub` (tier1) lands nothing when its real gate fails or dirties the tree,
  gates and lands only a tree holding the parent's new commit when the parent moved,
  stops before any merge into the parent when the parent is ahead of or diverged from its upstream,
  and removes ignored leftovers while keeping other files (D3).
- The three tier2 flows of `internal/pairteardown` assert the additions D4 lists (D4).
- A tier0 table covers every settlement of `settleClaim` (D4).
- `TestCommand_PushAndSyncFlow` (tier1) covers adding with a parent, adopting a live pair from origin,
  pushing and syncing on one hub,
  and a checkout and a reconcile that each refuse while the records origin is unreachable (D5).
- No test file of `internal/fabricengine` changes, and its flows pass (D6).
- The merge, removal, force-push and wrong-target rows D7 keeps pass at tier0 (D7).
- The six flows of `internal/gitrepo` hold every row D8 says must survive, at tier1 (D8).
- The code D9 lists for `internal/gitrepo` is gone, the tree builds,
  and the dead-code guard names no function of the package (D9).
- The code D9 lists for `internal/fabriccore` is gone, the tree builds,
  and the dead-code guard names no function of the package (D9).
- The code D9 lists for `internal/landingshed` is gone, the tree builds,
  and the dead-code guard names no function of the package (D9).
- The code D9 lists for `internal/pairteardown` is gone, the tree builds,
  and the dead-code guard names no function of the package (D9).
- A tier0 table gives each outcome of `namedConfigKeys` one row (D10).
- Review: the change description of each part states production lines, test lines, top-level tests and git calls
  before and after, measured as D12 says, with fewer test lines and no more git calls (D12).
- Review: no doc, pattern background, guard list or comment names a test, test file or function the part deleted (D11).

## Notes for the plan writer

- `docs/benchmarks/test-cut-landing-fabric.md` (removed) lists, at commit `77ef2fb2f`, which narrow test holds what.
- `beforeSync` in `internal/loomcli/finalize_queue_integration_test.go` shows how to act inside a real seam.
- `failingGate` in `internal/loomcli/finalize_queue_bisect_test.go` shows a shell gate that prints a failed tier summary.
