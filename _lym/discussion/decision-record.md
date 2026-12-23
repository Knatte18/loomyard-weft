## Goal

landingshed: trim the gate, fixer, batch, queue and parent lock tests

Takes: Parts L2 and L3 of D11, one part by the operator's decision of ten parts. Of D3 it builds the gate, verify, fixer, fix review and realign rows and the batch, queue, gather, join, pre-verify and parent lock rows, with what cut-landing-finalize-flow leaves of the verify, unlocked and pre-verify tests. The realign tests of aheadalign_test.go are not on D3's lists, so D2 decides them. Of D9 it builds queueUpkeepOrder with its step type and order test; the comment in runQueueUpkeep keeps the reason for the order. A stand-in row this part empties in docs/research/no-fake-other-modules/loom-landing.md is updated here.
Delivers: The gate, fixer, batch and lock tests hold only rows that guard a risk, and queue upkeep is two calls in a row.
Exports: No production symbol is added.

## Scope

The part changes these packages:

- internal/landingshed (about 200 changed lines)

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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F9 (class decision, severity MEDIUM, open in rounds 1)
  - errored-landing-lock-test-never-takes-lock (class design, severity MEDIUM, open in rounds 1)
  - escalate-stop-prefix-untested-through-finalize (class scope, severity MEDIUM, open in rounds 1)
  - fixer-attempt-record-writes-untested (class scope, severity MEDIUM, open in rounds 1)
  - kept-landing-report-copies-untested (class scope, severity MEDIUM, open in rounds 1)
  - loosened-check-trailers-and-description-omit-removals (class consistency, severity MEDIUM, open in rounds 1)
  - loosened-check-trailers-give-no-measured-cause (class decision, severity MEDIUM, open in rounds 1)
  - paused-lock-wait-halt-untested-through-finalize (class scope, severity MEDIUM, open in rounds 1)
  - run-landed-during-preverify-untested (class scope, severity MEDIUM, open in rounds 1)
  - stale-landing-failure-record-untested (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- Review: the part adds no facts struct, step enum or read-naming loop,
  and moves no rule into a pure function except the config-notice rule (D1).
- Review: each narrow test a part of `internal/landingshed` leaves in the files it owns is on D3's kept list,
  or is named in the change description with its risk or with the D2 bullet it stays under (D2, D3).
- Review: the narrow tests a broad step replaces are gone in the same landing as the step,
  and the part holds the content and waits D11 gives it (D1, D11).
- The code D9 lists for `internal/landingshed` is gone, the tree builds,
  and the dead-code guard names no function of the package (D9).
- Review: the change description of each part states production lines, test lines, top-level tests and git calls
  before and after, measured as D12 says, with fewer test lines and no more git calls (D12).
- Review: no doc, pattern background, guard list or comment names a test, test file or function the part deleted (D11).

## Rulings

<!-- lym:ruling arbiter-r1-a5b262 -->
- Ruled by arbiter on 2026-12-23, on finding F9, at round 1 at Code-Bouncer of run cut-landing-gate-queue: Accept the gap: the worded reasons of the Loosened-Check trailers stand in place of a measured cause and the removals stay, since the board entry and D2 ask for them by a rule about risks.
<!-- /lym:ruling arbiter-r1-a5b262 -->
