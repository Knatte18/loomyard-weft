---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:131
    summary: "D3 step 4 says an ahead or diverged parent stops the landing before any merge, but the lock-free pass has by then merged a diverged parent's upstream tip into the task branch, and the step undoes only the parent's states."
    fix: "In D3 step 4 (lines 131-132), replace \"stops the landing before any merge\" with a stop before any merge into the parent, with the parent's head asserted unchanged. Add that the lock-free pass may first merge the parent's upstream tip into the task branch, so the step runs on a task pair no later step lands, or resets that task branch to its earlier tip as it undoes the parent's two states. In the D3 acceptance criterion (line 523), say the same: it stops before any merge into the parent."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:465
    summary: "D12 reads a part's git calls from the package_costs row of lym gate report, which without --slug is the newest run of any worktree on the hub, so another task's tree can decide whether a part lands."
    fix: "In D12 (lines 465-467), name the command as `lym gate report --slug <the part's slug>`, read after the whole-package `--no-carry` run, for the before and the after figure alike, and require that the row's `measured` time equals that run's start. Replace \"the row's `measured` time shows it is the new one\" with that pair of conditions. State that the run carries no `-run` filter. In Figures today (line 41), say that the figures are the rows of slug `revert-landing-fabric-cut`, which hold 1,073, 1,906, 2,733 and 3,282 at tier1 for landingshed, pairteardown, fabriccli and gitrepo."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:291
    summary: "D7's \"Goes, unless\" group leaves the implementer to find out which rules no other test reaches, and C1 may read as reached a rule whose only other test F2 deletes; for many of the rules the answer is that nothing surviving reaches them."
    fix: "Replace the paragraph at lines 291-293 with two settled lists. Keep one table with a row per outcome for: `CleanReason`, `CodeTipSettleVerdict`, `HeadAnswerKept`, `JudgePairHealth`, `JudgePairSync`, `ScanFailurePollution`, `StaleBeamWorkspaces`, `RemoteOnly`, `MarkBeamVerdict`, `NewPairAnchor`, `DescribePushLockHolder`, `NewestLandingOf`, `LandingShortSHAsByRun` and `FailedTeardownSteps`; tier1 coverage of the `internal/fabricengine` tests and of the `internal/fabriccli` tests D5 keeps is 0% for each. The rest of the group goes: name sets, refusal text, clone checks, code-tip read, takeover slugs, junction health, hub workspace layout, the other landing listings, the parent and adopt preflight refusals and teardown result texts. State in D2 (line 106) that a test counts as reaching a rule only when D3 to D8 keep it. Unverified: tests of packages other than those two may reach a rule in the first list, and code-tip read, takeover slugs and `RefuseAddParent` were reached only by `internal/fabriccli` tests run before their trimming, so D5's kept steps must still reach them."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:444
    summary: "D11 gives the broad steps to L1 and T1 but the narrow rows they replace to L2, L3 and T2, while D1, D11's last bullet and acceptance criterion 3 call a part that leaves those rows for later not done."
    fix: "In the D11 table, add to L1 the rows that D3 steps 1 to 3 replace in `TestFinalizeVerify_DirtyTreeHalts`, `TestFinalizeVerify_RetryMergeInIsBracketedAgain`, `TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock`, `TestFinalize_MergesWithNoLockAndGatesUnderTheLock` and `TestFinalize_MergeJudgement`, and say that L2 and L3 take what L1 leaves of those tests. Add to T1 the ledger rows of `TestTeardown_CallSequence` that the ledger assertion in `TestRun_RemovalsEndTheSessionAndRemoveThePair` replaces, `SuccessfulRemovalDropsThePairsLedgerEntry` among them, and say that T2 takes the rest of that table."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:182
    summary: "D4 has TestRun_RemovalsEndTheSessionAndRemoveThePair assert that run mail is gone, but the package's tests install no mail dropper apart from the fakes in the run-mail test D4 deletes, so the drop does nothing in the flow and a stand-in dropper would be a new fake."
    fix: "Remove \"run mail\" from the assertions of `TestRun_RemovalsEndTheSessionAndRemoveThePair` (line 182), and move the run-mail test from the \"Into the flows or the claim table\" bullet (line 210) to the \"With nothing in its place\" bullet, noting that a lost drop leaves stale mail and is none of W, G, P or U."
  - id: F6
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:213
    summary: "D4 deletes TestCancelUnderWay with nothing in its place, though a cancel wrongly read as under way makes a pair with a live batten read as not alive and so skips its busy refusal (U), and the kept TestRegisteredBattenAlive_ReadsADobbyDrivenRun scripts that answer through a fake."
    fix: "Move `TestCancelUnderWay` from the \"With nothing in its place\" bullet (lines 212-216) to D4's kept, trimmed list with the risk U, trimmed to the rows `NoRecordAndNoLockIsNotUnderWay`, `FinishedIntentIsNotUnderWay` and `UnfinishedIntentIsUnderWay`. Name it in part T2. Unverified: whether a test of another package drives the real `cancelUnderWay` through a teardown."
  - id: F7
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:254
    summary: "D5's rationale says fabricengine's flows hold checkout and the core holds the refusals, but neither has a test that checkout or reconcile with an unreachable origin refuses instead of forking a records branch; only the deleted rest of TestCommand_AdoptRemoteWeftScenario does."
    fix: "In D5's broad tests, have `TestCommand_PushAndSyncFlow` also take the step `CheckoutRefusesUnreachableOrigin` of `TestCommand_AdoptRemoteWeftScenario`: checkout with the records origin unreachable refuses and leaves no local records branch. Name it in the D5 acceptance criterion (lines 527-528), and say in the Goes list that `ReconcileRefusesUnreachableOrigin` goes unreplaced. Correct the rationale (lines 254-255) to say that this refusal is held here. Unverified: that the step runs unchanged on the push flow's hub, and that it fails once checkout forks instead."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:517
    summary: "Acceptance criterion 2 and D2's \"Nothing else extends the kept lists\" leave no room for the tables D2's own bullets keep: unreached fabriccore rules, agent-file parsers and cheap pure tables."
    fix: "In acceptance criterion 2 (lines 517-518), accept a standing test that is on its package's kept list, is named with its risk, or is named with the D2 bullet it stays under. In D2 (line 110), replace \"Nothing else extends the kept lists\" with a sentence saying that only the bullets above extend them."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:430
    summary: "D10 shrinks internal/landingshed/finalize.go, which makes the file-length guard demand a lower entry in cmd/lym/filelength_test.go, an edit D11 does not let L5 make."
    fix: "In D11 (line 430), add to the edits a part may make outside its package the lowered ratchet entry of a file it shrinks in `cmd/lym/filelength_test.go`. In D10 (line 359), name that entry for `internal/landingshed/finalize.go` as L5's edit."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:446
    summary: "Two D9 removals, queueUpkeepOrder and the pairRemover interface, have no part in D11, while G1 and C1 name theirs."
    fix: "In the D11 table, add to L3 (line 446) the removal of `queueUpkeepOrder` and its step type with their order test, and to T2 (line 443) the removal of the `pairRemover` interface with `TestRemoveThrough_HandsTheRequestToTheOriginRemoval`."
  - id: F11
    severity: NIT
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:342
    summary: "D9 calls the field SeedDropped set and read only by a test, but production sets it in internal/fabriccore/replay.go and only a test reads it."
    fix: "In D9 (line 342), say that `SeedDropped` is set in `internal/fabriccore/replay.go` and read only by `internal/fabriccore/replay_test.go`, so its assignment goes with the field while `Dropped` still takes the seed commits."
---

# Round 1 review: the test cut of the landing, fabric and git packages

No finding blocks the record.
Its approach holds: extend existing flows, delete in the same part and extract one rule.
The findings are places where a stated fact, figure or part boundary would mislead the writer of a part.

### [MEDIUM] A diverged parent is stopped only after a merge into the task branch

**Location:** `_lym/discussion/decision-record.md:131`

**Issue:** `Finalize.Call` runs `mergeUnlocked` before `landUnderLock`.
For a diverged parent, `parentMergeTip` in `internal/landingshed/parentmerge.go` returns the upstream tip, and `mergeUnlocked` merges it into the task worktree.
`syncParent` stops the run only afterwards, under the lock.
`TestFinalize_LockFirstAndFastForward` expects this: "want the lock-free merge-in alone".
The flow shares one hub, so a later step that lands the same task pair would carry the upstream-only commit into the parent.
The existing-paths and walkthrough lenses reported the same defect.

### [MEDIUM] The git-call figure can come from another worktree's run

**Location:** `_lym/discussion/decision-record.md:465`

**Issue:** `runReport` in `internal/gatecli/report.go` keeps the newest cost per package and tier over every record the slug and since filters let through.
Without `--slug`, today's tier1 rows for three of the packages come from a run of `tent-out-4-sessions`, and they differ from the record's table.
With `--slug revert-landing-fabric-cut`, the rows match that table.
D12 lets this figure decide whether a part lands or is given up, and D11 lets parts run side by side.
Runs with a `-run` filter showed no cost row under this task's slug, so the whole-package run is needed.
The interactions and existing-paths lenses reported the same defect.

### [MEDIUM] The "goes, unless" group in D7 is not settled

**Location:** `_lym/discussion/decision-record.md:291`

**Issue:** The record hands the implementer a fact it could state: which rules in the group no other test reaches.
The answer also depends on another part.
`status` and its pollution verdicts are driven in `TestCommand_CleanHubScenario` and `TestCommand_MergeScenario`, which F2 deletes while C1 may be running.
I ran both packages at tier1 with coverage of `internal/fabriccore`: all of `internal/fabricengine`, and the `internal/fabriccli` tests D5 keeps.
Both runs passed.
The functions in the fix's first list had 0% in both, and a search found a test calling each of them only in `internal/fabriccore`.

### [MEDIUM] L1 and T1 add steps whose narrow rows belong to later parts

**Location:** `_lym/discussion/decision-record.md:444`

**Issue:** D3 trims the verify, pre-verify and unlocked-merge tests to what steps 1 to 3 do not reach.
D11 gives verify to L2 and pre-verify to L3, and L1 takes only tests "no later part names".
T1 adds the ledger assertion while the ledger rows sit in a table over fakes, which is T2's.
Followed as written, L1 and T1 fail the record's own rule and acceptance criterion 3.
The walkthrough lens reported the same defect.

### [MEDIUM] The removal flow cannot show that run mail is dropped

**Location:** `_lym/discussion/decision-record.md:182`

**Issue:** `dropPairRunMail` returns at once when no dropper is installed.
Production installs one from `cmd/lym/main.go`; in this package only `runmail_test.go` does, with fakes.
The dropper is process-wide state, and the three tier2 flows run in parallel.
The walkthrough lens reported the same defect.

### [MEDIUM] A deleted test alone checks when a cancel counts as under way

**Location:** `_lym/discussion/decision-record.md:213`

**Issue:** `registeredBattenAlive` answers not alive when `cancelUnderWay` says yes, and the busy refusals in `internal/pairteardown/skip.go` read that answer.
A `cancelUnderWay` that wrongly says yes therefore lets a pair in use be removed.
The kept `TestRegisteredBattenAlive_ReadsADobbyDrivenRun` replaces the function with a scripted answer, so no kept test of the package reads the real record or lock.

### [MEDIUM] The unreachable-origin refusal has no test after D5

**Location:** `_lym/discussion/decision-record.md:254`

**Issue:** `CheckoutRefusesUnreachableOrigin` and `ReconcileRefusesUnreachableOrigin` check that no local records branch is forked while origin may hold one.
A search of `internal/fabricengine`'s tests found unreachable origins only for removal, push and origin reports.
The checkout and reconcile tests of `internal/fabriccore` hold no such row either.
A fork made there would stand beside origin's records and diverge from them.

### [LOW] The acceptance criterion leaves out tables D2 keeps

**Location:** `_lym/discussion/decision-record.md:517`

**Issue:** A table kept because no other test reaches its rule is on no kept list and guards none of the four risks.
The criterion would fail it, and D2's last sentence contradicts the bullets above it.

### [LOW] L5 needs an edit D11 does not allow

**Location:** `_lym/discussion/decision-record.md:430`

**Issue:** `fileLengthFailures` in `cmd/lym/filelength_test.go` fails a listed file that is under its entry.
`internal/landingshed/finalize.go` stands exactly at its entry, so moving `namedConfigKeys` out forces that entry down.
D11 allows only D9's one-line edits and stale mentions outside the package.

### [LOW] Two D9 removals have no part

**Location:** `_lym/discussion/decision-record.md:446`

**Issue:** No L part names `queueUpkeepOrder`, and no T part names `pairRemover`.
The test holding the interface's fake goes unreplaced, so it fits neither T1's nor T2's description.

### [NIT] SeedDropped is set by production code

**Location:** `_lym/discussion/decision-record.md:342`

**Issue:** `internal/fabriccore/replay.go` assigns `result.SeedDropped = classes.Seed`, and only `internal/fabriccore/replay_test.go` reads the field.
Removing it is still right.

## Focus entries

- **Entry 1, deleted tests:** driven.
  `TestCancelUnderWay` guards U (F6), and the unreachable-origin steps lack a replacement (F7).
  The other named tests guard none of the four risks alone: the strand and session filters only choose names,
  the pull-request close acts on the run's own recorded pull request, and the merge group is held over real git in `internal/loomcli`.
- **Entry 2, what the deletions rest on:** driven, by reading and by coverage (F3, F7).
- **Entry 3, D8 and D9 claims:** driven.
  The claims hold apart from `SeedDropped` (F11).
- **Entry 4, added steps:** driven by reading.
  Each step is reachable on the existing seams except the diverged parent as worded (F1) and run mail (F5).
- **Entry 5, figures:** driven.
  The commands exist and a run may use them, once the row is read by slug (F2).
  Nothing found makes the no-rise rule unreachable for a part.
- **Entry 6, facts left open and part coverage:** driven (F3, F4, F8, F9, F10).

## Rejected

- bound-breaker finding 3, that the held-run-lock refusal takes two real minutes:
  `awaitRunLockFree` sleeps through `t.sleep`, which `SetSleepForTest` in `internal/pairteardown/export_integration_test.go` replaces, and the tier2 flows already use it.
- existing-paths finding 3, the part saying that a filtered run overwrites the cost row:
  this task's filtered tier1 runs left no tier1 cost row under its slug. The rest of that finding is kept as F2.
- handler, that the no-rise rule is judged against figures that vary from run to run:
  the differing rows come from other tasks' trees, not from repeated runs of one tree.
- handler, that D4 both keeps and deletes ledger rows:
  the kept standing-landing rows refuse a removal, and the deleted ledger rows only clean up after one.
- handler, that D8 does not place `TestPushWithRetry_RetriesARealRefusalOfATagPushedByItsFullRef`:
  D8's push flow takes tag pushes, and the rubric excludes incomplete enumeration.
