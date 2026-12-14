```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F15 proposal as carried out in commit `ae732320b` (`seedHaltedRun` now calls `configengine.Set` in place of `hubforge.SeedBoltConfig`).

no findings

I tried these failure cases against the proposal and none holds:
- **Uncommitted Bolt checkout:** `SeedBoltConfig` committed its write, and its doc comment warns that a dirty Bolt checkout changes what the destruction gate decides. `TestListHubs` runs no destructive verb after the `Set`. `AddPair` succeeds after it, and the level is read from the file, as the tier1 pass shows.
- **Inert fixture:** with `readHalt` forced to `AutonomyOff`, the test fails on `inbox 1`, so the assertion still turns on the level.
- **Sparse write instead of a whole-file overwrite:** `Set` keeps any keys the beam file already held. The assertions that pass depend only on `autonomy`.
- **New imports:** the `--guards` run passed with `beamsetting`, `configengine`, `dobbyengine` and `yamlengine` added to the test.

No tool calls made, and no throwaway repository created.
