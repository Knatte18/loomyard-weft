verdict: fixed

## Parent changes

## Fixes

- `a1be582de` fixes the tier-2 failure of `internal/reedcli`, which failed outside any test: `TestSmokeSessionReconcile` left a `lym loom pusher --board` running in its fixture hub's Bolt checkout. The stencil seed pass now starts the board's detached pusher after it commits, so every lym command the smoke tests run against a fixture hub can start one, and the pusher waits out its push interval past the test's end. A new `stopHubPushersOnCleanup` helper in `internal/reedcli/smoke_test.go` kills every pusher whose working directory is under the hub before the hub is removed, and fails the test if one survives the kill for 10 seconds. It is wired into the four smoke tests that run the built binary against a hub: `TestSmokeSessionReconcile`, `TestSmokeDebugLog`, `TestSmokeColdStart` and `TestSmokeAttach`. `lym gate test --tier 2 ./internal/reedcli` now passes: 254 passed, 2 skipped, 0 failed. No process was left running. No assertion was loosened.
