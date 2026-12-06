# beamcli tests: run serial tests in parallel and share hub rigs

Lets more of `internal/beamcli`'s integration tests run in parallel, and folds several that each built a hub into subtests over one shared rig.
It is a partial step toward the fabricengine-style rewrite that `docs/research/speed/test-time-remeasure-2026-12-06/report.md` proposes for the package.
That rewrite is not built: no decisions moved into I/O-free code, and no table tests were added.

## What changes

- `stepAutonomy` in `autonomytoggle.go` takes the directory and the child's environment as arguments.
  It no longer reads the working directory itself; the toggle's command resolves it with `lymcwd.Getwd()` and passes `nil` for the environment, so the verb behaves as before.
  `TestStepAutonomy_WritesTheLevelOfTheBeamItRunsIn` now passes its own directory and environment instead of calling `t.Chdir` and `t.Setenv`, so it runs in parallel.
- `TestMain` in `testmain_test.go` clears the strand-name variable once for the whole package.
  `TestHubIntakeDeps_ReadsTheBoard` no longer sets it per test, so it runs in parallel too.
- In `dobbydeps_integration_test.go`, the landing tests that shared one hub shape are subtests of `TestHubDobbyDeps_LandingSeamsOverOneRig`:
  `LandsOnlyAFlaggedBeam`, `MarkReadyCommitsAnUncommittedFlaggedRecord`, `FileTaskReleasesTheTaskAndCodeReviewCapsReadTheHubConfig`,
  `PullRequestRecordedReadsTheBeamLandingRecord` and `LandNoticeReadsTheRunsWorktreeLayer`.
  `TestHubDobbyDeps_RunSettingsReadTheBoardOncePerTick` keeps a landing rig of its own, since it rewrites the whole board.
  `TestWireDobby_StaleStampReconcilesTheHubBase` no longer uses `landingHub` and builds its own hub.
- In `dobbynoticestamp_integration_test.go`, the orch-mail tests are subtests of `TestHubDobbyDeps_RunMailsCarryTheRunsAutonomy`
  (`RunNoticePostCarriesTheRunsAutonomy` and `RunListingPostsARefusedAutonomy`).
- Each assertion of the folded tests is kept.
- `dobbyreexec_unix_integration_test.go` drops a fixed one-second sleep inside its poll loop; the poll already waits for the log lines.
- The research study's `outcome` and its entry in `docs/research/README.md` are updated to say this work was done.

## Design decisions

- The landing subtests share one rig and run in order.
  The first needs a beam not yet flagged ready;
  the landing-record and land-notice subtests need no landing record and no worktree-layer setting before them.
  The test's doc comment states this.
- The strand name is cleared in `TestMain` rather than per test.
  A search of the package's `_test.go` files for `StrandNameEnv` finds only that call, so no test sets the variable;
  a test that sets it later must not run in parallel.

## Check by hand

- No timings were measured for this description, so it makes no claim that the tests got faster.
  The study's `outcome` in `report.md` and in `docs/research/README.md` states that the serial phase was cut and that the total moved within the spread of a shared host.
  No measurement in this change supports either statement; check them or reword them to what the diff shows.
- The package's before and after timings, two runs each with
  `lym gate test --wait --no-carry --host local --tier 1 ./internal/beamcli -- -count=1 -v`, are not given here and are still to be taken.
- Moving the package's decisions into I/O-free code with table tests was proposed by the study and not done.
  Decide whether to build it as a follow-up.

## Merge danger

**Door:** two-way

**Blast radius:** beamcli
