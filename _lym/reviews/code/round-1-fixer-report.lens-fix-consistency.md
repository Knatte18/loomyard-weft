```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F3 change set (the comments on `farmRig.server`, `farmRig.port` and `reconnect` in `internal/gatecli/farmrun_integration_linux_test.go`, commit ee916bb13).

no findings

The new wording agrees with every writer of the two fields shown by the fixer's search and reads:
- `connect` starts `server` on `r.port`.
- `reconnect` does the same.
- `startRootFarm` (`farmdotnetrootmode_integration_linux_test.go:26-29`) sets `port` from `pair` and `server` from `StartRootFarm` with that port's pairing.
- `startFarm` and `TestFarmFlowsOnOneLiveFarm` set `port` from `pair`.

The reworded `reconnect` doc agrees with `connect`'s "on the listener of the rig's port". The search over `internal/gatecli/*_test.go` showed no other comment naming `startFarm` as the writer of either field.

The servers that `refuseASecondFarmAndDrain` starts are never stored in `server`, and the new field doc does not claim they are in a way a reader of the field would be misled by.

Tool calls: none. Throwaway repositories: none.
