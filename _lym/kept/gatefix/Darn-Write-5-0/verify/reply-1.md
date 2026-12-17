Fixed: `TestSeamMarkers_ReflectiveTestsAreMarked/RealTree_EveryReflectiveTestIsMarked`, every listed test.
Added `//lym:seam internal/shellguard#StrayLymDirs` to these reflective tests (commit 54ca6038e):

- `internal/battencli/wire_seams_test.go`: `TestWire_EverySeamFilled`
- `internal/loomcli/wiring_beam_test.go`: `TestWire_BeamRecipe`
- `internal/loomcli/wiring_darn_test.go`: `TestWire_DarnRecipe`
- `internal/loomcli/wiring_seams_test.go`: `TestWire_EverySeamFilled`
- `internal/testkit/envkit/envkit_test.go`: `TestFullEnv_FillsEverySeam`, `TestNilSeams_ReportsExactPaths`, `TestNilSeams_SkipsNilLegalPaths`

`lym gate test --gate darn-write` exits 0.
Left: nothing.
