```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F3 comment fix, covering every writer of `farmRig.server` and `farmRig.port` and every comment that names one.

Findings left unchecked: none. F3 is the only fixer-owned finding. F1 and F2 are decision-class and were not changed.

**no findings**

- The writers of `server` are `connect` (`farmrun_integration_linux_test.go:243`), `reconnect` (`:252`) and `startRootFarm` (`farmdotnetrootmode_integration_linux_test.go:29`).
- The writers of `port` are `startFarm` (`:235`), `TestFarmFlowsOnOneLiveFarm` (`:619`) and `startRootFarm` (`:26`).
- The new field comments name no writer, so they hold for all of these.
- The servers `refuseASecondFarmAndDrain` starts (`:497`, `:501`) set neither field, so they do not contradict the comments.
- The search found no other test comment that names `startFarm` as the sole writer or pairer. The `reconnect` doc is updated.

Tool calls:
1. Grep of `internal/gatecli` tests for `startFarm`, `reconnect`, `startRootFarm` and uses of `.server`/`.port`, plus `_lym/landing/summary.md`: my context did not show all test files or the summary's mentions.
2. Grep of `internal/gatecli` tests for server-start calls and rig field assignments: my context lacked a package-wide list of server starts.

No throwaway repositories created.
