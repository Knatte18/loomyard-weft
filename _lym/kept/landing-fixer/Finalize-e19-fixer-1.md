verdict: fixed

## Parent changes

## Fixes

- ec4cc5712 — `internal/hubview/gateruns_integration_linux_test.go` called `lymbin.BuildFarm`, which the parent removed when lym became the farm server, so the hubview test package failed to compile under tier2. The test now installs `lymbin.Build(t)`'s binary through `lymbin.InstallFarm`, the way the parent's own farm tests do. `lym gate test --tier 2 ./internal/hubview` passes 48 of 48, `TestGateRows_ShowTheHubsRunOfItsListenersQueueReport` included.
