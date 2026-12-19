```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to the goal points of the decision record.

**Decisions** (decision record alone: the board entry's `## Goal`; there are no `Added after Discussion` entries)
- D-Aim: rewrite `internal/boardengine`'s tests as a few broad flow tests, the way 42172d7c2 rewrote fabricengine, each building one fixture and walking a whole flow.
- D-Done1: every behaviour the old tests asserted is asserted by a flow test, or the change description names why it is dropped.
- D-Done2: the package's git calls per tier run, as `lym gate report` gives them, fall by at least half.

**Changes and what they trace to**
- C1. `originreconcile_integration_test.go`: two hub-scope cases (13 pairs) merge into one hub (8 pairs); the raddlefile, raddleback, pruned, removedraddle and snapshot rows go, and the earlier-snapshot check moves onto `removed`. Traces to D-Aim and D-Done2. Dropped rows are named for D-Done1.
- C2. `originreconcile_integration_test.go`: the failed-push case merges into the Bolt replay case, which moves from `TestReconcileOrigin_OwnedElsewhere` into `TestReconcileOrigin_EndedRuns`. This saves one hub. Traces to D-Aim and D-Done2.
- C3. `boltreplay_integration_test.go`: the one-repository case uses a plain clone in place of `hubforge.CloneSecond`. Traces to D-Done2.
- C4. `sync_integration_test.go`: `TestSync_CommitsEveryFileTheRenderOfABoardWriteMade` folds into the board-write step of `TestSync_Scenario`. Traces to D-Aim and D-Done2.
- C5. `statuspushed_integration_test.go`: the success row of `TestBoard_SetStatusPushed` goes, and the done-mark rows gain a local-status check. Traces to D-Aim and D-Done1.
- C6. Header and doc comments in the changed files. Forced by C1–C5.
- No change traces to nothing.

**Coverage of each decision**
- D-Aim: partly built, by C1, C2, C4 and C5. Only four test files are touched, and they are trimmed and merged, not rewritten as broad flows. Untouched:
  - `pushreplay_integration_test.go`, which the research doc names among the heaviest tests;
  - `holdwrite_integration_test.go`;
  - `ownerset_integration_test.go`;
  - `endedset_integration_test.go`;
  - `registrysetter_integration_test.go`;
  - the rest of `boltreplay_integration_test.go`;
  - `TestReconcileOrigin_OwnedElsewhere`'s remaining hubs.
- D-Done2: not met. The branch's own tier-1 run (call at 2026-12-19T12:41:31, after HEAD `ffe69b6d1` was committed at 12:40:46) gives `internal/boardengine` 4,799 git calls. The board entry's figure was 5,382, so the cut is about 11%, not half.
- D-Done1: mostly built; one dropped assertion is unnamed (finding 3).

**Findings**

1. BLOCKING · scope · `internal/boardengine` (the package's integration tests as a whole)
   - Summary: D-Done2 is not built. The package's git calls fall from about 5,382 to 4,799 per tier-1 run, about 11%, against the required halving.
   - Evidence: `lym gate report --slug boardengine-broad-flow-tests`, `package_costs` row for `internal/boardengine` tier 1: `"latest":{"git_calls":4799,…"measured":"2026-12-19T12:41:31…"}`. Decision record line 15. `_lym/landing/summary.md:39-42` defers the check instead.

2. MEDIUM · scope · `internal/boardengine/*_integration_test.go`
   - Summary: D-Aim is only partly built. The diff trims rows and shares fixtures in four files and leaves the other git-running test files as they were. It neither rewrites the package as a few broad flow tests nor names the files it left out.
   - Evidence: decision record line 6. `git diff --stat` touches 4 files. `docs/research/test-git-call-sources.md:163-172` names the `TestPush_BoardReplay` subtests among the heaviest, and the diff does not touch them. The summary's "What changes" lists only the four files.

3. LOW · scope · `internal/boardengine/statuspushed_integration_test.go:372`
   - Summary: D-Done1 gap. The dropped `PushesBeforeItReturns` row asserted that a push which reaches origin waits out no backoff (`wantBackoff` nil). No surviving status-path test asserts this, and the change description names neither the drop nor a reason.
   - Evidence: diff lines 382-405 and 418-419 (the old row and its backoff check). `statuspushed_integration_test.go:149-151`: the done-mark rows pass `nil` for the delay seam and assert no delays. `_lym/landing/summary.md:22-24` says the done-mark rows "cover everything the dropped row asserted" and lists only the error, the origin status and the local status.

Tool calls: none; my inherited context held everything this lens needed. I created no throwaway repositories.
