# Fix the flaky reedcli Ctrl-C smoke subtest

`reedcli-ctrlc-smoke-flaky` · Note · bug, testkit

`internal/reedcli` `TestSmokeSelvage/SurvivesCtrlCAtIdlePromptAndKillsOnlyAForegroundJob` failed and passed on a second run in two landings on 2026-12-19: gate-report-slowest-tests (c01609a3d) and dobby-pass-panic-containment (d14247705), as both commit messages record.

Find why it fails on a first run and fix the test or the code, so no landing pays a rerun.
