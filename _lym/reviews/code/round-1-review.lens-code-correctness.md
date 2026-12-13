```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran one concrete case through each function and branch the diff adds or changes.

**Per function and branch: case run, verdict**

- `hubWriteRefusal`, empty strand name (the operator), module `creel`, in the prime. The slug check is skipped, `IsPrimeWorktree` is true, and it returns "". The operator and hub orch may still write creel. Correct.
- `hubWriteRefusal`, task session, `sandboxWrite` returns an error. It returns the "cannot be settled" refusal with the cause. Correct.
- `hubWriteRefusal`, task session, not permitted. It returns the refusal naming `creel.sandbox_hubs`, and the creel branch is not reached. Correct.
- `hubWriteRefusal`, task session, permitted, module `creel`. It returns the creel refusal, which names both keys, before the prime check, so the result is the same in a non-prime worktree. Correct.
- `hubWriteRefusal`, task session, permitted, module `loom`. It falls through to the prime check: "" in the prime, the task-worktree refusal elsewhere. Same as before the diff. Correct.
- `hubWriteRefusal`, task session, permitted, module "" (reconcile). It falls through to the prime check.
  - The guard only runs on a write whose module `configreg.Lookup` matched by exact `m.Name ==` (`internal/configreg/configreg.go:219-226`). So no alias or case variant of `creel` can reach the guard under another string.
  - The reconcile apply can write creel.yaml in only three ways, and none sets a list:
    - It prunes unknown keys.
    - It writes a header-only base when the file is absent. The creel registration has no `OpenMaps` and no `SeedsFromPrime` (`configreg.go:163`), so nothing seeds from the prime.
    - It removes retired stubs.
  - The creel `ConfigSpec` declares no `CrossMoves` (`internal/creelconfig/config.go:52-62`). The only `CrossMoves` table in production code is arras's (`internal/loomengine/arras.go:161`), so no other module's key moves into creel.
  - The claim that a reconcile sets no value its caller chooses holds for creel. Correct.
- `refuseHubWrite` with a nil guard returns (0, false). A guard that fails returns `output.Err` of the error. A refusal returns `output.Err` of the refusal. The module is passed through unchanged. Correct.
- `editOne`, default layer and machine layer. The guard gets `module`, which equals `mod.Name` because `Lookup` matches exactly.
  - The machine layer for creel is refused earlier by `selectedLayer`, since creel declares no machine key, so the guard is never reached there.
  - The menu reaches this function through `editOne` (`menu.go:78`).
  - Correct.
- `setModule`, default layer and machine layer: same as `editOne`. Correct.
- `realHubWriteGuard`: the closure forwards `module` and reads the strand name each time it is called. Correct.
- `runReconcile`: `guard("")` adapts the new guard to `reconcileDefaultLayer`'s no-argument guard. A dry run never calls it. Correct.
- `applyPreset`:
  - An empty preset is refused before the guard.
  - A worktree of no hub is refused before the guard.
  - A module the registry lacks panics before any guard call or write.
  - A guard that refuses or fails on the k-th module returns before the write loop, so no module is written. The new `language` row in `TestApplyPreset` pins this with 0 commits.
  - Guards run in order and stop at the first refusal, so the message names the first refused module.
  - Correct.
- `creelconfig` rename (`configModule` to `Module`, `trustedHubsKey` to `TrustedHubsKey`): the values are unchanged, and `KeyName` and `ConfigSpec` use the new names. Correct.
- New `TestDispatchLayers` creel row. It sets `tented_slack_daily_bytes` from a permitted task session in the prime, and the creel branch refuses before the prime check.
  - It asserts the exit code is 1, the error holds `taskSession` and `creel.trusted_hubs`, and the file is unchanged.
  - If `dispatch` passed "" or another name instead of the module, the write would succeed and the row would fail. The row is effective.
  - Correct.
- `taskSessionGuard` helper: `permitted` is captured per call, and `fx.layout` is bound per row. Correct.

**Findings**

None. No case I ran produced a wrong result, a swallowed or misreported error, or inconsistent state on a failure path.

**Throwaway repositories**

None created.

**Tool calls**

1. `configreg.Lookup`, the rest of creel's `ConfigSpec`, and `moveAcrossModules`: the manifest did not show whether module names can be aliased, or whether creel declares cross-module moves that a reconcile could apply.
2. A grep for `CrossMoves` across `internal`: to confirm that no other module's table moves a key into creel, which would let a reconcile write a list value.
