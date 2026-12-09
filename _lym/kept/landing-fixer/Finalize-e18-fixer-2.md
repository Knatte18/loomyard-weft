verdict: fixed

## Parent changes

## Fixes

- 06d1ceafc — `TestOverview_RealFilePassesCheck` failed because the `PATTERN-pair-remote` rule text in `PATTERN.md` ran to 318 characters, over the 280 cap. The commit rewords the entry to 274 characters and keeps every rule, the hub-round push per repository included. The `internal/pattern` tier2 run passes, 70 of 70.
- d220b3912 — `internal/beamcli` failed outside any test: `TestDobby_ReexecsOntoAReplacedBinary` left a `loom pusher --board --round-window` process running. The test's dobby set `FABRIC_SKIP_PUSH=1`, but a board write starts the board's pusher unless `BOARD_SKIP_GIT` is set. That pusher used to push at once and exit; it now waits for the next push round, so it outlived the test. The test now also sets `BOARD_SKIP_GIT=1`, as `autonomytoggle_integration_test.go` already does. The `internal/beamcli` tier2 run passes, 359 passed and 1 skipped, with no process left running.
