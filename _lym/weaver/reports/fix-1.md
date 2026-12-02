# Fix 1

- `cmd/lym.TestCLIForm_EveryCommand`: fixed. The `lym config` Long text was 2002 bytes against the 2000 cap.
  I dropped "with no editor" from the `--print` and `--unset` sentences in `buildConfigLong`, 32 bytes.
- `internal/hubreconcile.TestEnsure_MovesKeysAcrossModules`: fixed in the test. The fixture gave the `jacquard` recipe block a `loom.discussion` area,
  which an old build never wrote, so the move correctly carried it into `motif`.
  The fixture's `jacquard` block now holds only the old `tapestry` module.
  The test also asserts that `light.tapestry` gained `motif`, and that `light.jacquard` holds `jacquard` and no `motif`.
  A tier1 run of the test passes; the tier0 `cmd/lym` and `configcli` runs pass.
