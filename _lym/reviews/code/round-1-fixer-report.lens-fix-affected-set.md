```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Task: lens fix-affected-set, rerunning each set-premised finding's search.

- F3: the base `TestFarmBar` row names against the current ones differ only by the two added rows (inherited slot, copies). Every removed row is restored.
- F6: after the fix, the only gate-config writes during the shared flows after `rig.pair` are none. The `gate.slots` write sits before `rig.pair` at `farmrun_integration_linux_test.go:668`. The other `setGateKey` sites are in the life-cycle helpers, on the rig's own hub. The `farmmodules`, `farmroute` and `farmattempt` integration files write no config.
- F2: the only index entry for the study is `docs/research/README.md:452-453`, and both it and `report.md` were updated.
- F5: not rerun. The restored refusals and the no-listener checks match the base's set, as the fixer's red-check showed.
- F1: not checked; it is deferred.

Throwaway repositories created: none.

Tool calls:
1. Bash: diffed base and current `TestFarmBar` row names, listed every `setGateKey` in the farm integration files, and listed every reference to the study. My context held no base row list and no cross-file listing.
2. Bash: grepped the shared-flow files for `configengine.Set`, `gateslot.SlotsKey` and `.yaml` writes. My context did not show those files' contents.
