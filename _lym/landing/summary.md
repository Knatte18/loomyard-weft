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
  A pusher first killed once the patience is spent renews it, so it gets a full patience to vanish before the cleanup's killed-only check.
  The verb's words come from `fabriclayout.PusherCommand`, so no literal copy of them can go stale.
  `TestWaitForFixtureProcessesToExit_KillsWhatOutlivesItsPatienceAndAPusherAtOnce` gains a row for a stand-in process whose argv names the pusher.
  The row requires the cleanup to return inside the fixtures' 10 s patience, with the process killed by SIGKILL.
- **One parent push flow over the four-pair template.**
  `TestParentPush_PlainRunsOnThePrime` copied a 13-pair template.
  With `TestParentPush_BeamRunsOnThePrime` and `TestParentPush_ABeamParentsLandings`, the three tests built about 25 pairs.
  `TestParentPush_FlowOverOneHub` copies the shared four-pair runs template, which `TestLocalLanding_FlowOverOneHub` already uses.
  Its later steps add the pairs they land.
  It keeps the scenarios that prove a seam over real git:
  - an unreachable origin that later answers, with held records released;
  - a prime owned elsewhere, refused until adopted;
  - a dropped landing under a newer one, refused until rebased, which removing its pair does not record again;
  - a dropped landing whose records stay held, whose reset waits out a dirty file and a held landing lock, and whose held commit stays off origin once the ledger is gone;
  - a beam parent's dropped landing, refused until rebased with its `lym fabric push` step, and a beam member's landing pushed through the beam's own target;
  - the hand-over of a landed beam run taken over on origin alone, through a pass and through `SettleRefused`;
  - a dropped run owned elsewhere, reset and handed over;
  - a landing no entry records, refused until recorded, and a lost ledger recorded again past Finalize;
  - a done or pruned run's landing that origin holds, which records nothing;
  - a done run's landing that origin lacks, which is recorded again;
  - a failed done write, which holds back no push of a later landing, doubles the interval and is made again;
  - a failed hand-over, made again;
  - a done write that the board's origin refuses, which pushes nothing behind origin and returns the refusal.

  The 13-pair and the unworked two-pair start states of `runsHubStartStates` go with the tests that used them.
- **Single-seam tests share hubs.**
  - The pusher start, the drift verdict seam, the Describe table's drift verdict and the Go driver deps now run as steps of `TestWire_SeamsReadTheHubsConfigAndRecords` over one copy.
    Before, they were four parallel tests with four copies.
    The study's group table says six wiring tests could be steps over one hub, its redesign step says seven, and it names none of them.
    This change folds six: these four and the two notice tests below.
    `startpusher_test.go` is removed.
  - The two serial notice tests become `TestNoticeSeams_StampTheNoticesTheyPost`, which uses one copy.
    Each step compares only the subjects it posted itself.
  - `TestCodeSubject_Real`, `TestTaskMergeBase_FollowsTheMergedTip` and `TestDarnDeps_BranchWorkSeams` repeated one merge setup.
    They become `TestSubjects_FollowTheTaskAcrossAMergedParentTip`, which runs the setup once and removes or rewrites the merge record between steps.
  - `TestApproveDiscussion_Real` and `TestSeedDiscussedRecord_Real` copied one hub per row, 13 in all.
    Each now copies one hub and runs its rows in order.
    Each row starts from `resetDiscussionState`, which removes the board entry, the stored record file, the working-copy record and support log, and any blocking path.
    The two seed rows that commit run last, and the later one stores a record of its own, so the commit it asserts at HEAD is its own.
- The study's preamble and its index entry in `docs/research/README.md` record that ranks 2 and 5 were acted on; its status stays `open`.

## Design decisions

- The pusher is killed by its argv in the test cleanup, not ended through the hub's process records.
  The cleanup knows only the temp root, and the pusher's own lock and ledger die with the temp dir.
  Whether a verb should leave a pusher behind in a hub with no run is a separate question, left open.
- The parent push scenarios dropped are these:
  - a landing commit removed from the parent;
  - a beam parent held back whole;
  - an older tip pushed past a run owned elsewhere.

  `runpusher`'s `TestDecideParentPush` pins the decisions of all three.
  The failed done write, the failed hand-over, the recorded-again landings and the done write behind a refusing board origin have no tier0 row,
  so they stay steps of the flow.
- The refused-reset and dropped-landing scenarios merge into one step over one run, since the drop holds the records before the reset is tried.
- The approve and seed rows now run in sequence under a test that stays serial for its `t.Setenv`.
  Before, its rows ran in parallel over their own copies.
  The rows' own work is file writes and at most two commits, and they now make 2 hub copies where they made 13.

## Measurements

Each figure comes from `lym gate test --wait --host local --no-carry --tier 1 ./internal/loomcli -- -count=1 -v`, with the hub's gate status read before each call.
Before is the fork base `c771b88ee`, and after is `51ac32cfe`.
The package ran alone in its gate slot every time, but the machine was shared.
Another worktree's whole-tree tier2 run held the other gate slot during both before calls, at a load of 21 to 27.
Another worktree's tier0 run held the other slot when the first after call started, and no other slot was held when the second started;
the one-minute load read 18.5 to 19.5 around both.

| Figure | Before | After |
|---|---|---|
| Package test time (go's `ok` line) | 56.1, 57.5 s | 31.7, 24.1 s |
| `TestHubEvents_WritingVerbsRecordOneEventEach` | 11.0, 12.2 s | 0.95, 0.79 s |
| The parent push tests, summed | 35.4, 46.0 s | 20.7, 14.5 s |

The package figures overstate the change, since the before calls shared the machine with a tier2 run and the after calls did not.
`TestLoomVerbsOverABadReedPair`, which this change leaves alone, took 11.6 s before and 7.7 and 5.6 s after.
The 10 s wait for a leftover pusher is gone:
`TestHubEvents_WritingVerbsRecordOneEventEach` fell from 11.0 and 12.2 s to 0.95 and 0.79 s.

## To check by hand

- The package-time cut is not shown under equal load: the before calls ran beside a tier2 run and the after calls did not.
  To settle it, run `./internal/loomcli`'s tier1 at `c771b88ee` and at this branch's head interleaved under the same load, and compare the package's `ok` lines.
  The per-test drops above stand without that comparison.
- In `TestParentPush_FlowOverOneHub`'s `ADroppedLandingUnderANewerOneRefusesUntilRebasedAndARemovedPairIsNotRecordedAgain`,
  the assertion that a removed pair's landing is not recorded again was never seen failing.
  Breaking `prepareParent`'s `entry.Dropped[run]` skip in `internal/runpusher/parent.go` leaves the step green,
  since `dropLandedElsewhere` drops a re-recorded landing again in the same pass.
  The flow pins only that end state; a `runpusher` unit test asserting that `RecordLanding` is not reached for a dropped run would pin the skip itself.

## Merge danger

**Door:** two-way
**Blast radius:** loomcli

Only `internal/loomcli` test files change, plus the study's preamble and index line.
