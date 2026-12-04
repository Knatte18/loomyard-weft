```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the F3 fix changed.

no findings

The change is comment-only (`farmRig`'s `server` and `port` field docs, and the `reconnect` doc), so no branch, signature, behaviour or test changed. I checked the new wording against every writer:
- `server` is written by `connect`, `reconnect` and `startRootFarm`, each on `r.port`'s listener.
- `port` is set from `pair` before each of those writes: in `startFarm`, `TestFarmFlowsOnOneLiveFarm` and `startRootFarm`.
- The two `startServer` calls in `refuseASecondFarmAndDrain` use a local `port` and don't touch the rig fields, so they don't contradict the docs.

Tool calls: one grep over `internal/gatecli/*_test.go` for server starts and `.server`/`.port` uses. The parent's earlier grep didn't cover plain `startServer(` calls or reads of `r.server`.
