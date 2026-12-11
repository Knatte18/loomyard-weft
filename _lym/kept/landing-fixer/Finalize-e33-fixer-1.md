verdict: fixed

## Parent changes

## Fixes

- `eaa21b88f` fixes `TestSmokeSessionReconcile/UpSurvivesAScrubbedStateFileWhileTheSessionIsUp` in `internal/reedcli/smoke_lifecycle_test.go`. The test expected the recovering `up` after deleting `reed.json` to leave Selvage alone. Under D3, reconcile now spares every pane a live identity record binds, so the strand panes survive. The subtest now asserts the session holds exactly the new Selvage pane and the strand panes it held before the scrub, each alive, with the old Selvage pane gone. The commit carries a `Loosened-Check` trailer for the dropped Selvage-only and process-gone assertions. `lym gate test --tier 2 ./internal/reedcli -- -run TestSmokeSessionReconcile` passes all subtests.
