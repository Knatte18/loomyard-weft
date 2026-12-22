```yaml
lens: bound-breaker
outcome: reported
```

Task: attack the record's claims and bounds (lens bound-breaker), read-only, six tool calls used.

**Claims attacked**

- D1 commit figures (net test and production lines of the four commits): held. The three deleted test files with 174 lines also held.
- D3 step 1, cap zero reaches the spent-fixer halt: held. `rec.Spent >= 0` is true, so the call goes to `endSpent`, which writes the attempt record and halts with `HaltFixerSpent`.
- D3 step 2, a dirty tree after a passing gate lands nothing: held.
- D3 step 3, the parent moves during the lock-free merge: held.
- D3 step 4, a parent ahead of or diverged from its upstream stops the landing before any merge: **broken** (finding 2).
- D3, folding the leftovers test pays for steps 1 to 4: held as a measured budget. The figure is a sum of single-test runs, and the log says so.
- D3, queue, bisection and owed-push paths run in `internal/loomcli`: held.
- D4, the claim rows become a table over a pure `settleClaim`: held.
- D4, the refusal flow also covers a run lock that stays held: **broken** as a cheap step (finding 3).
- D4, `TestRemoveThrough_HandsTheRequestToTheOriginRemoval` goes unreplaced: held. A lost discard leaves a branch standing, and force is checked by the refusal probe first.
- D4, `TestSessionsOfOtherPairs` goes unreplaced: held. The list only feeds the housekeeping probe, and gc runs with a prune expiry.
- D4, all order rows go: held for W and U. A session end that errors is still checked by the kept busy rows, which run the whole `Run`. A refused snapshot row still shows that no removal follows.
- D6, one edit in `internal/fabricengine`: held (`pairbranch.go:187`).
- D8, the host-wait lock test is the reason in two guard entries: held.
- D9, no production caller of `Push` or `PushCoalesced`: held in `internal`, `cmd`, `tools` and `lymnet`. No interface takes a `Push` with a `RefNamespace` either.
- D9, `pushSleep` has one test user: held.
- D9, `CodeHasOrigin` is never read: held.
- D9, `SeedDropped` is set only by a test: **broken** (finding 4).
- D9, a reversed queue upkeep loses the outcome and not the landing: held. `Backstop` writes the landing from the mark before it looks at the entry, and `Prune` leaves the mark alone.
- D10, the stops of `syncParent` are held: held for the stops that guard W and P. The transport stop is held by `TestLocalLanding_FlowOverOneHub`.
- D12, the tier2 row covers all tiers up to tier2: held (`LYM_TEST_TIER: 0-2`).
- D12, the row's `measured` time shows it is the part's own run: **broken** (finding 1).

**Findings**

1. MEDIUM, `design`. Location: `decision-record.md`, D12 (lines 465–467) and "Figures today" (line 41).
   - Summary: the `package_costs` row is the newest run of any worktree on the hub, so its `measured` time does not show that it is the part's run.
   - Counterexample, seen today: the tier1 rows for `pairteardown` (2,528), `fabriccli` (3,054) and `landingshed` (1,119) are all measured at 19:08:40. The tier1 run that started at that second belongs to `tent-out-4-sessions`. The `gitrepo` row (3,406, 19:10:09) matches a run of `lym-long-lived-heap-cut`.
   - Effect: these differ from the record's 1,906, 2,733, 1,073 and 3,282. D11 lets parts of different packages run at the same time, beside other tasks. D12's rule that more git calls stop a landing can then be decided on another branch's count, in either direction.
   - Fix: read the row with `lym gate report --slug <part's slug>`, for the before and the after run alike. State that each run is a whole-package run of that worktree. Say that today's figures are hub-wide.
   - Evidence: `internal/gatecli/report.go:500-505` (`latestCost` holds a host and a start, no slug or commit) and the report's help text for `--slug`. The output of `lym gate report --since 2026-12-22`, `tier_runs` against `package_costs`, shows the matching start times.

2. MEDIUM, `design`. Location: `decision-record.md`, D3 step 4 (lines 130–132) and its acceptance criterion (line 523).
   - Summary: the claim that such a parent stops the landing before any merge is false. The lock-free pass first merges the parent's upstream tip into the task branch, and only then does `syncParent` stop under the lock.
   - Counterexample: with a diverged parent, `parentMergeTip` returns `tips.Upstream`, and `mergeUnlocked` merges it into the task worktree. The task branch then holds the upstream-only commit. The step undoes the two states of the parent, but the record says nothing of the task branch. A later step on the same hub would land that commit.
   - Fix: say that it stops before any merge into the parent, and assert that the parent's head is unchanged. Have the step also reset the task branch, or run it on a pair that no later step lands.
   - Evidence: `internal/landingshed/parentmerge.go:80-101`; `mergeUnlocked` in `internal/landingshed`, called from `Finalize.Call` ahead of `landUnderLock`. `TestFinalize_LockFirstAndFastForward` in `internal/landingshed/finalize_test.go` expects one merge-in for these rows ("want the lock-free merge-in alone").

3. MEDIUM, `design`. Location: `decision-record.md`, D4 (lines 184–185).
   - Summary: the refusal for a run lock that stays held takes two real minutes on the tier2 flow, and the record does not say how the wait is shortened.
   - Counterexample: the flow builds its teardown with `pairteardown.New`, so the wait sleeps for real. Both routes to the refusal, `awaitRunLock` and `awaitRunLockOrPass`, wait `runLockWait`, which is 2 minutes, for a holder that does not pass. A context deadline would end the wait with a context error instead of the refusal. D4's own rationale says "a hung lock and a spent wait cannot be provoked cheaply for every stop", which contradicts the added step.
   - Fix: drop this refusal from the flow and leave it to the kept `TestLoopTeardown_LockMarkAndRunLockWait`, `TestAwaitRunLockOrPass` and held-lock row. Otherwise name a test-only way to shorten the sleep.
   - Evidence: `internal/pairteardown/loop.go:21`, `internal/pairteardown/skip.go:191-212`, `internal/pairteardown/teardown.go:944`. A search of `internal/pairteardown/export_test.go` for `ForTest` helpers shows only `ClosePairPullRequestForTest`.

4. NIT, `consistency`. Location: `decision-record.md`, D9 (line 342).
   - Summary: `SeedDropped` is described as "set and read only by a test", but production sets it. Only the reads are in a test.
   - Fix: say that `internal/fabriccore/replay.go` sets it and only a test reads it, so the assignment goes with the field.
   - Evidence: `internal/fabriccore/replay.go:528` (`result.SeedDropped = classes.Seed`); reads at `internal/fabriccore/replay_test.go:243` and `:252`.

**Tool calls**

1. `removal.go`, `removethrough_test.go`, `EndSession` and callers of the session and run-lock helpers: the context held only their names.
2. `runQueueUpkeep`, `landingqueue`'s `Backstop` and `Prune`, and `endSpent`: needed for D9's ordering claim and D3 step 1, and not shown before.
3. `lym gate report` help and full cost rows: the context held only the counts, not the row's fields or scope.
4. `git show --numstat` of the four commits, and a search for the removed symbols and any interface with that `Push`: D1's figures had not been checked, and interfaces had not been searched.
5. `tier_runs` by slug, `report.go`'s row types, `skip.go`, `Call` and `mergeUnlocked`: needed to attribute the rows and trace the lock-free merge.
6. The in-flight probe's users, `stopPairStrands` and `registeredBattenAlive`: one hop past the deleted `TestSessionsOfOtherPairs` and `TestLiveStrandGUIDs`.

No throwaway repository was created.
