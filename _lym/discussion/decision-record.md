## Goal

```markdown
`internal/reedcli` `TestSmokeSelvage/SurvivesCtrlCAtIdlePromptAndKillsOnlyAForegroundJob` (`internal/reedcli/smoke_selvage_keepalive_test.go`) failed and passed on a second run in two landings on 2026-12-19: gate-report-slowest-tests (c01609a3d) and dobby-pass-panic-containment (d14247705), as both commit messages record.

Find why it fails on a first run and fix the test or the code, so no landing pays a rerun.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-19): No test seam: the Ctrl-C smoke flake is a scheduling race

Decision: The fix changes the test only (retype the survival line until the shell answers; wait for pane_current_command to show the job before the second Ctrl-C). No red-first test is required.

Rationale: The failure depends on scheduling under load on Septim, so no test fails on the merge base every time.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
