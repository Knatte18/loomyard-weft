verdict: fixed

## Parent changes

## Fixes

- cdc7e0a77 — `TestStepAutonomy_WritesTheLevelOfTheBeamItRunsIn` left a `loom pusher --board` process running in its hub's Bolt directory, which failed `internal/beamcli` outside any test. The `lym config beam --set` child records a config-change event, and that record's commit starts the board's pusher through `boardengine.SpawnSync`, which `FABRIC_SKIP_PUSH` does not gate. The test now also sets `BOARD_SKIP_GIT=1`, which skips the event record's commit and its pusher start without touching the autonomy write the test checks. `lym gate test --tier 2 ./internal/beamcli` passes: 347 passed, 0 failed, 0 skipped, exit 0.
