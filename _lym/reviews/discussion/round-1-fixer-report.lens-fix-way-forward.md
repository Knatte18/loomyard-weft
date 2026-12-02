```yaml
lens: fix-way-forward
outcome: reported
```

Lens fix-way-forward: I checked that each refusal, next step, row and test the fix introduced can be reached and makes progress.

**LOW: the run-seed move in D4 has no criterion that drives it**
- Changed text: Acceptance criteria, the `configreg` bullet: "`LayerRunSettings` over the same entry, after the in-memory move of a run's seed, returns the `jacquard` setting".
- Problem: D4 puts the run seed's in-memory move in the caller `internal/battencli/runsettings.go`, outside `configreg`, and `PrepareRunSettings` refuses an old name. So a `configreg` test can only call `MoveRunSettings` and then `LayerRunSettings` itself. No criterion checks that the seed path calls the move before those functions refuse the old name.
- Evidence: `internal/battencli/runsettings.go:43` and `:49` call `configreg.PrepareRunSettings` and `configreg.LayerRunSettings` directly. `internal/configreg/runsettings.go:143` and `:147` show `LayerRunSettings` calling `PrepareRunSettings` on both blocks.
- Consequence: if that wiring is missing, a run whose entry an older build wrote fails its seed. That is the halt D5's Bound says cannot happen.

The other ways forward hold:
- The warnings and refusals in D5 each name a command that reaches the cross-module pass. `lym config reconcile --apply` runs `ReconcileAll`. `--layer default --apply` runs `ReconcileHubWideAt` through `reconcileDefaultLayer`.
- Only the `--layer default` path removes the stub, and it is reachable from the prime worktree.
- The rows added to `TestLoadConfig_Loads` and `TestLoadConfig_Refuses` can be built: those tests already seed the board dir, the anchor and the local layer. The warning can be captured with `logcapture.CaptureVerbose`, as `internal/configengine/layers_test.go:503` does.

No throwaway repositories created.

Tool calls:
- I grepped `internal/loomengine/config_test.go` and `config.go` to see whether the new loom rows can seed the local and board layers; my context did not have those test fixtures.
- I grepped those files for log capture, to see whether a loom test can assert the warning; my context did not show how warnings are captured.
- I read `internal/configengine/config.go:350-390` to see how the unknown-key warning is emitted; my context showed only its opening.
- I grepped `configengine` for its logger hook to find the capture helper; my context did not have `logcapture`.
