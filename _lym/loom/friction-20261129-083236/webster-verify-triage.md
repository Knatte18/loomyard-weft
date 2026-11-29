Integration-suite triage: non-regression verify failures

These identities failed the first verify run and passed or vanished on rerun (flaky):

- github.com/Knatte18/loomyard/internal/battencli, first run's log /home/knatte/Code/loomyard-LYMHUB/fabric-core-teardown/.lym/verify/verify-1.log

  ```text
  === CONT  TestOverviewCmd_RefusesOutsideThePrime/the_hub's_task_pair
  --- PASS: TestOverviewCmd_RefusesOutsideThePrime/the_hub's_task_pair (0.00s)
  === CONT  TestOverviewCmd_RefusesOutsideThePrime/a_directory_that_is_no_git_worktree
  --- PASS: TestOverviewCmd_RefusesOutsideThePrime/a_directory_that_is_no_git_worktree (0.00s)
  === CONT  TestWithTaskWorktree/a_present_task_worktree_gives_a_seam_over_it
  --- PASS: TestWithTaskWorktree/a_present_task_worktree_gives_a_seam_over_it (0.00s)
  === CONT  TestWithTaskWorktree/an_absent_task_worktree_gives_no_seam
  --- PASS: TestWithTaskWorktree/an_absent_task_worktree_gives_no_seam (0.00s)
  === CONT  TestWiredTeardown_RemovesTheBenchPairsBeforeTheTaskPair/BothPairsAreRemoved
  --- PASS: TestOverviewCmd_RefusesOutsideThePrime (1.33s)
  --- PASS: TestWithTaskWorktree (0.07s)
  --- PASS: TestDobbyRuns_ReadsTheKeptCancelTheHandOverMarkTheOwnerAndTheBoltHold/BattenWaitRecordWithNoDriverReadsDied (0.26s)
  === CONT  TestWiredTeardown_RemovesTheBenchPairsBeforeTheTaskPair/ARefusedBenchArchiveKeepsTheTaskPair
  --- PASS: TestRunDeploy_WritesTheLogAndReportsExitCodeAndTimeout/CommandOutlivingTheTimeoutIsTimedOut (0.21s)
  --- PASS: TestRunDeploy_WritesTheLogAndReportsExitCodeAndTimeout (0.00s)
  === CONT  TestTeardownPushSeams_PushesOffLetTheRowFinishWithoutTouchingThePair/GitOff
  --- PASS: TestTeardownPushSeams_PushesOffLetTheRowFinishWithoutTouchingThePair/GitOff (0.00s)
  === CONT  TestTeardownPushSeams_PushesOffLetTheRowFinishWithoutTouchingThePair/PushesOff
  --- PASS: TestTeardownPushSeams_PushesOffLetTheRowFinishWithoutTouchingThePair/PushesOff (0.00s)
  --- PASS: TestTeardownPushSeams_PushesOffLetTheRowFinishWithoutTouchingThePair (0.54s)
  --- PASS: TestDobbyRuns_ReadsTheKeptCancelTheHandOverMarkTheOwnerAndTheBoltHold/PairFailedOnTheNetworkWithNoRecordYetReadsWaiting (0.29s)
  --- PASS: TestDobbyRuns_ReadsTheKeptCancelTheHandOverMarkTheOwnerAndTheBoltHold (0.00s)
  --- PASS: TestBattenIntegration_Rows/FourRowRun/FourRowRun_SeedsChildCommitsAndTearsDown/darn (0.87s)
  --- PASS: TestBattenIntegration_Rows/FourRowRun/FourRowRun_SeedsChildCommitsAndTearsDown (1.93s)
  --- PASS: TestBattenIntegration_Rows/FourRowRun (1.97s)
  === RUN   TestCreelCLI
  === RUN   TestCreelCLI/every_verb_refuses_a_standalone_repository_naming_that_creel_needs_a_hub
  --- PASS: TestCreelCLI/every_verb_refuses_a_standalone_repository_naming_that_creel_needs_a_hub (0.01s)
  === RUN   TestCreelCLI/hubs_lists_the_recorded_hubs_that_pass_the_lookup_check_and_starts_no_daemon
  === RUN   TestCreelCLI/hubs_lists_the_recorded_hubs_that_pass_the_lookup_check_and_starts_no_daemon/an_empty_record_prints_an_empty_list
  === RUN   TestConfigOverRealHub/reconcile_--layer_default_prunes_the_keys_the_template_lacks_in_the_Bolt_checkout_and_commits_them/a_failed_apply_leaves_the_board_files_as_they_were
  --- PASS: TestBattenIntegration_Rows/TeardownLocal/AwaitingChildDoneTeardown_ArchivesTheRunRecords (0.68s)
  --- PASS: TestBattenIntegration_Rows/TeardownLocal (3.39s)
  --- PASS: TestBattenIntegration_Rows (0.00s)
  --- PASS: TestWiredTeardown_RemovesTheBenchPairsBeforeTheTaskPair/ARefusedBenchArchiveKeepsTheTaskPair (0.47s)
  --- PASS: TestConfigOverRealHub/reconcile_--layer_default_prunes_the_keys_the_template_lacks_in_the_Bolt_checkout_and_commits_them/a_failed_apply_leaves_the_board_files_as_they_were (0.15s)
  --- PASS: TestWiredTeardown_RemovesTheBenchPairsBeforeTheTaskPair/BothPairsAreRemoved (0.72s)
  --- PASS: TestWiredTeardown_RemovesTheBenchPairsBeforeTheTaskPair (0.00s)
  FAIL
  FAIL	github.com/Knatte18/loomyard/internal/battencli	19.341s
  ```

