```yaml
lens: code-tests
outcome: reported
```

code-tests lens: for each behaviour the diff adds or changes, find the test that would fail if that behaviour broke.

Behaviours and the tests that pin them:
- **`NewIndex` is removed and no main package is left with an unreachable function.** Pinned by `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (`cmd/lym/testonlycode_linux_test.go`), the upkeep guard that reported the defect.
- **`NewSlottedIndex` with nil slots, empty waitDir and nil progress builds the unslotted loader.**
  - The test callers in `internal/loomshed` and `internal/loomcli` that the diff moves onto this path pin it, for example the glyph-fixture rows of `TestNewPlanGate` and `TestValidatePlan_CardChecks` in `internal/loomshed/gates_test.go`, which assert findings from the plan gate.
  - The nil-slots path itself was already pinned before this diff: `internal/loomcli/validateprogress_test.go:59` calls `NewSlottedIndex(..., nil, "", c.progress.report)` and asserts the stage lines.
  - The slotted-against-unslotted comparison in `internal/planglyph/glyphchain_integration_test.go:555-580` builds the unslotted side as `index{matcher, loader: goListLoader{timeout: time.Minute}}`, which the diff leaves unchanged.
- **`planglyph`'s own tests keep the failing types loader.**
  - Before the diff, `TestMain` swapped `defaultTypesLoader` to `failingTypesLoader{}` for every tier. Now `testmain_test.go:25` declares it with that value, and `index_test.go:58,251`, `delta_integration_test.go:122` and `planglyph_test.go:23-34` read it. The loader each test runs with is the same as before.
  - No test asserts "never spawns go list" directly, and none is owed: this is a test-harness setting with no production behaviour behind it.
- **The changed comments in `doc.go` and `index.go`, and the reasons in `cmd/lym/treesitterlink_integration_test.go`.** Static prose, so exempt. The allowlist reasons are not asserted. The allowlist keys are unchanged and still pinned by the tree-sitter link test.

Findings: none.

Tool calls:
1. Read `internal/planglyph/glyphchain_integration_test.go:550-580` and `internal/loomcli/validateprogress_test.go:40-75`, to confirm which tests exercise the unslotted and nil-slots paths of `NewSlottedIndex`. The manifest held only grep hits for those lines.
