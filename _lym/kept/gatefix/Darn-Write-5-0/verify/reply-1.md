## Fixed

- `internal/loomcli.TestWire_EverySeamFilled` (`c.env.WeaverDeps.Rename.Run is nil`):
  `wire` now sets `Run: languageconfig.RunRenameCheck`, the runner a nil field already selected, so behaviour is unchanged.
  Committed as `fix: wire the rename check runner into the Weaver dependencies`.
  `lym gate test --gate darn-write` then passed its tier1 run (0 failed).

## Left: not in the report and not caused by my edit

`lym gate test --gate darn-write` still exits 1, so the re-run of the gate is likely to fail on the first item.
Both items come from the `Run` field of `websterengine.RenameTooling`.

- `internal/testkit/envkit` `TestSeamMarkers_ReflectiveTestsAreMarked/RealTree_EveryReflectiveTestIsMarked` (guard tier0):
  these tests lack a `//lym:seam internal/websterengine#RenameTooling` line:
  - `TestWire_EverySeamFilled` in `internal/battencli/wire_seams_test.go` and in `internal/loomcli/wiring_seams_test.go`
  - `TestWire_BeamRecipe` in `internal/loomcli/wiring_beam_test.go`
  - `TestWire_DarnRecipe` in `internal/loomcli/wiring_darn_test.go`
  - `TestFullEnv_FillsEverySeam`, `TestNilSeams_ReportsExactPaths` and `TestNilSeams_SkipsNilLegalPaths`
    in `internal/testkit/envkit/envkit_test.go`
- `internal/testkit/envkit` `TestFullEnv_FillsEverySeam`, `TestNilSeams_ReportsExactPaths` and
  `TestNilSeams_SkipsNilLegalPaths` fail in `lym gate test ./internal/testkit/envkit`, each on `WeaverDeps.Rename.Run`
  being nil in the kit's `FullEnv`.
  The darn-write run did not report them.
  Setting `Run: languageconfig.RunRenameCheck` where the kit builds `WeaverDeps` should clear them.
