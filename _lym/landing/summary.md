# Cut internal/loomcli's test waits and hub copies

`internal/loomcli`'s tier1 tests lost about 10 s to an idle wait and spent the rest of their time largely starting git for fixtures.
This change acts on ranks 2 and 5 of `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md`.
It leaves the queue and landing flows (rank 3) as they are.

## What changes

- **The fixture cleanup ends the pusher at once.**
  `waitForFixtureProcessesToExit` (`internal/loomcli/smoke_helpers_test.go`) waited its full 10 s patience for a `lym loom pusher` that a verb left running.
  The pusher waits out its push interval, so it never exits first.
  The cleanup now kills any process under the test's temp dirs whose command line holds the pusher verb's words, and it does so without waiting.
  Every other process still gets the patience.
  The verb's words come from `fabriclayout.PusherCommand`, so no literal copy of them can go stale.
  `TestWaitForFixtureProcessesToExit_KillsWhatOutlivesItsPatienceAndAPusherAtOnce` gains a row for a stand-in process whose argv names the pusher.
  The row requires the cleanup to return well inside a one-minute patience, with the process killed by SIGKILL.
- **One parent push flow over four pairs.**
  `TestParentPush_PlainRunsOnThePrime` copied a 13-pair template.
  With `TestParentPush_BeamRunsOnThePrime` and `TestParentPush_ABeamParentsLandings`, the three tests built about 25 pairs.
  `TestParentPush_FlowOverOneHub` copies the shared four-pair runs template, which `TestLocalLanding_FlowOverOneHub` already uses, and adds three beam pairs.
  It keeps the scenarios that prove a seam over real git:
  - an unreachable origin that later answers, with held records released;
  - a prime owned elsewhere, refused until adopted;
  - a dropped landing whose records stay held, whose reset waits out a dirty file and a held landing lock, and whose held commit stays off origin once the ledger is gone;
  - a beam member's landing pushed through the beam's own target;
  - the hand-over of a landed beam run taken over on origin alone.

  The 13-pair and the unworked two-pair start states of `runsHubStartStates` go with the tests that used them.
- **Single-seam tests share hubs.**
  - The pusher start, the drift verdict seam, the Describe table's drift verdict and the Go driver deps now run as steps of `TestWire_SeamsReadTheHubsConfigAndRecords` over one copy.
    Before, they were four parallel tests with four copies.
    `startpusher_test.go` is removed.
  - The two serial notice tests become `TestNoticeSeams_StampTheNoticesTheyPost`, which uses one copy.
    Each step compares only the subjects it posted itself.
  - `TestCodeSubject_Real`, `TestTaskMergeBase_FollowsTheMergedTip` and `TestDarnDeps_BranchWorkSeams` repeated one merge setup.
    They become `TestSubjects_FollowTheTaskAcrossAMergedParentTip`, which runs the setup once and removes or rewrites the merge record between steps.
  - `TestApproveDiscussion_Real` and `TestSeedDiscussedRecord_Real` copied one hub per row, 13 in all.
    Each now copies one hub and runs its rows in order.
    Each row starts from `resetDiscussionState`, which removes the board entry, the stored record file, the working-copy record and support log, and any blocking path.
    The two seed rows that commit run last, and the later one stores a record of its own, so the commit it asserts at HEAD is its own.
- The study's preamble and its index entry record that ranks 2 and 5 were acted on; its status stays `open`.

## Design decisions

- The pusher is killed by its argv in the test cleanup, not ended through the hub's process records.
  The cleanup knows only the temp root, and the pusher's own lock and ledger die with the temp dir.
  Whether a verb should leave a pusher behind in a hub with no run is a separate question, left open.
- The parent push scenarios dropped are those whose outcome is a decision over plain facts:
  - a landing commit removed from the parent;
  - a dropped landing under a newer one;
  - a beam parent held back whole;
  - an older tip pushed past a run owned elsewhere;
  - a failed done write and the doubled interval;
  - a failed hand-over made again;
  - a done or pruned run's landing recorded again;
  - a lost ledger re-recorded past Finalize;
  - a done write behind a refusing board origin.

  `runpusher`'s `TestDecideParentPush`, `TestParentOwnedRefusalNamesTheAdoptOfItsSubject` and `TestRun` pin the decision rows.
  The last four scenarios were integration checks with no tier0 row of their own, so their proof over real git is gone.
- The refused-reset and dropped-landing scenarios merge into one step over one run, since the drop holds the records before the reset is tried.
- The approve and seed rows now run in sequence under a test that stays serial for its `t.Setenv`.
  Before, its rows ran in parallel over their own copies.
  The rows' own work is file writes and at most two commits, and they now make 2 hub copies where they made 13.

## Measurements

Each figure comes from `lym gate test --wait --host local --no-carry --tier 1 ./internal/loomcli -- -count=1 -v`, run alone on this machine, with the hub's gate status read before each call.
Before is the fork base `c771b88ee`, and after is `fa47543c2`.
Another worktree's whole-tree tier2 run held a gate slot during every one of the four calls, at a load of 21 to 27.

| Figure | Before | After |
|---|---|---|
| Package test time (go's `ok` line) | 56.1, 57.5 s | 61.6, 69.7 s |
| `TestHubEvents_WritingVerbsRecordOneEventEach` | 11.0, 12.2 s | 1.8, 2.8 s |
| The parent push tests, summed | 35.4, 46.0 s | 14.4, 20.1 s |
| Tests in tier1 | 2,299 discovered | 2,289 discovered |

The package figures do not show the change.
They swing with the other tier2 run beside them, and `TestLoomVerbsOverABadReedPair` alone moved from 11.6 s to 16.4 s with no change of its own.
The serial wait is gone: the after logs show no pusher killed after a patience, where every before log shows one killed after 10 s.

## Merge danger

**Door:** two-way
**Blast radius:** loomcli

Only `internal/loomcli` test files change, plus the study's preamble and index line.
`docs/research/README.md` and the study's preamble are also edited by the `internal/gatecli` task-gate change now in flight, so a merge of the two meets a text conflict on the same outcome lines.
