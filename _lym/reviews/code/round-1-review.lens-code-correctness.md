```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff's added and changed functions, run case by case against the removed code.

**Checked** (correct unless marked):

- **Finalize pass order** (`Call`, `detachedStop`, `mergeUnlocked`):
  - Cases run: first pass, `again` from pre-verify, freed lock, no queue, queue read error, landed entry with a moved head, failed GitHub-need read, transport error on the parent tip.
- **Under the lock** (`landUnderLock`):
  - Cases run: tented GitHub landing, held and merge-first entry, step order with and without a retry, merge-in-required twice, dirty guard, failed head read.
- **Parent sync and refusals** (`syncParent`, `dirtyParentReason`, `DirtyParentRefusal`):
  - Cases run: empty dirty list, each tips relation, each fast-forward refusal, unreadable parked merge.
- **Config, land check, reconcile** (`configChangeNotice`, `landCheck`, `reconcileVerdict`, `reportStop`):
  - Cases run: failed read, beam landing keys, zero blockers, unreachable origin, stopped entry with and without a follow-up.
- **Owner checks** (`ownerChecks`, `handOver`, `handedOverStop`):
  - Cases run: held work, empty owner, no seams, hand-over returning nil, failed owner read.
- **Queue** (`leadQueued`, `gateWatched`, `followTaskHead`, `joinQueue`, `ownLandingCommit`, `keepOutOfBatches`, `mergeNeedsSession`, `holdsFixerChange`):
  - Cases run: zero and one member, no entry, unreadable attempt record.
- **Batch and gather** (`bisectBatch`, `failAsCulprit`, `landPrefix`, `gatherBatch`, `queueHoldsFullBatch`, `runsDue`):
  - Cases run: each gate verdict, leader already left out, guard refusal, move that does not happen, first poll, unchanged due set, a run with no rows.
- **Hand-off and pre-verify** (`pushParent`, `preVerify` and its helpers, `checkGate`):
  - Cases run: ledger on and off, failed head, failed entry read, moved task or parent head.
- **Fixer and fix review** (`gateAndFix`, `judgeFixerChange`, `runFixer`, `endSpent`, `judge`, `run`, `runFixReview`, `AcceptFixReview`, `rebaseAfterParentMerge`):
  - Cases run: spent equal to cap, joined batch, empty baseline, escalate, deleted remote branch, timeout, unparsable report.
- **Ahead-align, guard, pre-merge** (`RunAheadAlign`, `check`, `ensure`, `stillHeld`, `pauseRequested`, `lockWaitKind`, `clear`):
  - Cases run: undecodable record, start failure, paused with no holder, unreadable lock record, stop error with and without a GUID.
- **Gate** (`checkResult`, `rerunTestFailure`, `failedTestsProbe`, `repeatsFailure`, `verdict`, `checkHead`):
  - Cases run: nil flaky seam, each status, negative exit, tier list `[]` and `[0]`. **The `[0]` case is wrong** (finding 1).
- **Pull request review** (`decide`, `openPullRequest`, `closeRecordedPullRequest`, `gateBeforeRestart`, `syncText`, `wake`, `pollStatus`, `pollFailure`, `gateHead`, `judge`, `foreignHeadHalt`, session functions):
  - Cases run: each PR state, unknown state, empty commit list, ended review with a moved head, failed mail post.
- **Pull request landing** (`needsGitHubOnDisk`, `pullRequestLanding`, `landingForDecision`, `recordedBeamLanding`, `mergeOnGitHub`, `mergeRefusalReason`, `parentPushBlocks`):
  - Cases run: nil mode seam, closed pull request in all three ways, merged beam pull request with lacked commits, each refusal kind.
- **Destroy-gate rules** (`PathOwnership`, `BranchOwnership` and their engine readers):
  - Cases run: zero facts, every proof kind, each failed read.
- **Other fabric rules** (host git, records pull, floor source, routes, rescue, rescued branch, config files, leftovers, archive tag and namespace, pair completeness, code worktrees):
  - Cases run: empty parent branch, missing upstream, detach marker, healthy junctions with no origin record.
- **Anchor and remove** (`refuseAnchorChange`, `refuseForeignOwner`, `refuseUnfinishedRun`, `moveAnchor`, `remover.run`, `settleGonePair`, `removeVerdict`, `reconcileForRemove`):
  - Cases run: gone worktree, reconcile error, unreachable origin, pair not found with and without `--remote`.
- **Teardown** (skip, session-down, quiet wait, owned end, cancel, claim, `RemovePair`, `clearStray`, origin seams, `registeredBattenAlive`, `probeQuiet`, run read):
  - Cases run: failed gone or landed read, held lock under both busy policies, parked run, missing code tip.
- **gitrepo** (`resolvePushDestination`, `recordPush`, `moveTrackingRef`):
  - Cases run: named remote, unconfigured remote, remote with no refspec, absent ref with empty sha, keep-newer with an ancestry error.

**Findings**

1. **LOW · design · `internal/landingcore/gate.go:288` (`judgeHeadFailure`, `case f.TopTier > 0`)**: a `pr-review` gate key whose highest tier is 0 now words the fallback as "the pr-review gate failed" instead of "failed at tier 0".
   - **When:** the log names no failed tier or build, and `g.tiers(g.key)` answers `[0]`.
   - **Before:** `headFailureReason` returned "failed at tier %d" with `slices.Max(list)` whenever `err == nil && len(list) > 0`.
   - **Now:** `verifyGate.judge` in `internal/landingshed/verifygate.go` sets `TopTier = 0`, which the rule reads as "no tiers read".
   - **Why it matters:** the task keeps refusal words unchanged. `gate_test.go` has no row for this boundary.

**Tool calls**

1. Refusal kinds, `listShown`, `dirtyPathList`, `memberSlugs`, `refuseAnchorChange` and the `ReadConfigChanges` early return: the diff showed their callers but not these bodies.
2. `timeToFinalize`, `pastLastReview` and the `verifytree` advice methods: they are now called eagerly or for every result, and their bodies were not in the diff.

I created no throwaway repositories.
