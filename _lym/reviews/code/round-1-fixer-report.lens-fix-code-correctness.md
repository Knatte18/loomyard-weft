```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fix's changed text through the fix-code-correctness lens.

no findings

The fix changed only prose in `docs/research/ts-farm-node-dist-send.md`. It changed no function, branch, signature or test, so there were no code inputs to trace and no added test to red-check.

I checked the new claims against the code already in context, `internal/gatecli/farm.go:151-169,272-309`:
- **F1 line.** "again at most once a minute" matches the `time.Since(anchorRead) >= anchorToolchainRecheck` guard with `anchorToolchainRecheck = time.Minute`. "a read that differs from the version it provisions drains it" matches `farmcore.DrainToolchainMoved` in `listenerDrainCause`.
- **F2 line.** The drain cause, `v22.24.0` against the provisioned `v22.23.5`, matches `drain_cause` and `provisioned` in the sandbox `listener.json`. "lost the farm at 15:37:39" matches `lost.at` 14:37:39Z, given the log's local times are UTC+1.

No further tool calls made.
