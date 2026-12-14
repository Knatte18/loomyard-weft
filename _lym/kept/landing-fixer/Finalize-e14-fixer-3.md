verdict: fixed

## Parent changes

## Fixes

- e38aa2871 fixes both findings of the fix review. It removes `gitShimKeepWarmCap`, the hub-wide `keep_warm_cap` `setConfig` line and the `claudeengine` import from `internal/creelcli/smoke_broker_gitshim_test.go`, so the file now matches the parent's version from 2505cf4c6 (`git diff 5d81da852` on it is empty). The test's tented role still gets its 30 s cap through `loadedCapFor`. With the override gone, the resolved `brokerKeepWarmCap` comment in `smoke_broker_test.go` is accurate again, since 5 s is once more the default cap of every tented call, so that file is unchanged. `lym gate test ./internal/creelcli` passed tier0 (70 passed, 0 failed). `lym gate test --tier 2 ./internal/creelcli -- -run TestSmokeTentedGitReachesTheHostThroughTheShim` ran the test on this machine and every subtest passed; it was skipped on farm machine septim because that kernel lacks Landlock.
