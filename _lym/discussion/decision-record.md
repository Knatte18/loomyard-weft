## Goal

fabriccore: trim the push, pull, Bolt, merge, removal, teardown and takeover tables

Takes: Parts C2 and C3 of D11, one part by the operator's decision of ten parts, over the helper file of cut-fabriccore-small-tables. Of D7 it builds the push, pull, replay, Bolt, failed-push record, origin judge and targets, ended runs and records reads, and the merge, landing, removal, teardown, takeover and anchor tables. TestPlanBoltSquash, TestCheckSquashedChain, TestBoltSquashRule and TestRealignVerdict keep their names.
Delivers: These tables hold a row per outcome that guards a risk, and the package's cut is whole.
Exports: No production symbol is added.

## Scope

The part changes these packages:

- internal/fabriccore (about 650 changed lines)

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

### Added after Discussion (answerer, 2026-12-23): The board entry's two additions to D2 apply; up to 3 measurement calls

Decision:

(1) The board entry's section "Changes to D2" applies to this run and wins over D2 and over any fate of a test that the record gives under D2.
D2 has a fifth risk, a record or a run state written wrong, and a narrow test that alone guards against it stays, or its assertion moves into a kept flow.
A refusal is judged once per verb that must make it: before you delete a test of a refusal, name the kept test that drives the same refusal through the same verb, and when a fake loses a field, do so for every test that set the field.
Where nothing kept covers such a break, add a row or an assertion to an existing flow, never a new narrow test.
(2) Up to 3 calls in total of `lym gate test ./internal/fabriccore --no-carry --tier 1`, in your own worktree, one at a time in the foreground: one before the first edit, one after the last, and a third only to repeat the after run when your edits changed after it.
Read the git calls from the `package_costs` row of `lym gate report --slug cut-fabriccore-push-merge`; a row counts only when its `measured` time is, to the second, the `start` of that run in `tier_runs` (D12).
No `--host` value is needed, since the calls compare git call counts and not times.

Rationale:

The board entry states that its two additions "win over D2 and over any fate of a test that the record gives under it", and the record's D2 does not hold them.
D12 asks for a whole-package run before the part's first edit and states the figures before and after, so an after figure taken before a later edit does not describe what lands. It rests on: Board entry cut-fabriccore-push-merge, section "Changes to D2": "They win over D2 and over any fate of a test that the record gives under it." and its items 1 and 2, with the closing line "Where nothing kept covers such a break, add a row or an assertion to an existing flow, never a new narrow test."
Decision record D12: "read after a whole-package `lym gate test ./internal/<package> --no-carry --tier 1` run in the part's own worktree." and "The before run comes ahead of the part's first edit."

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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - parent-tips-relation-unasserted (class scope, severity MEDIUM, open in rounds 1)
  - up-to-date-merge-record-read-uncovered (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- Review: the part adds no facts struct, step enum or read-naming loop,
  and moves no rule into a pure function except the config-notice rule (D1).
- Review: each narrow test a part of `internal/fabriccore` leaves in the files it owns is on D7's kept list,
  or is named in the change description with its risk or with the D2 bullet it stays under (D2, D7).
- Review: the narrow tests a broad step replaces are gone in the same landing as the step,
  and the part holds the content and waits D11 gives it (D1, D11).
- The merge, removal, force-push and wrong-target rows D7 keeps pass at tier0 (D7).
- Review: the change description of each part states production lines, test lines, top-level tests and git calls
  before and after, measured as D12 says, with fewer test lines and no more git calls (D12).
- Review: no doc, pattern background, guard list or comment names a test, test file or function the part deleted (D11).
