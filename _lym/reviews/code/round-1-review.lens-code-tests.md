```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or changes, find the test that would fail if it broke.

**Critical behaviours and the tests that pin them:**

1. **Batcher re-sign boundary** (`resignTargets` in `boundary.go` and `dag.go`). If a naming card shared a batch with the card that re-signs its member, wrong code would land. Pinned by:
   - `internal/batcher/cost_test.go:263-282`:
     - two `csharp` rows, where a later card using or targeting a re-signed member starts a new batch (`wantSizes {1,1}`);
     - a `go` row, where no boundary is drawn under a kind that re-signs no member.
   - The `dag_test.go:226-258` re-sign rows cover the same thing for the DAG batcher.
   - If `resignTargets` returned nothing, or ignored `ResignsMembers`, these rows would fail.
2. **C# re-sign accept and way-forward through `plan.ParseMintedID`** (`resign.go`). A wrong parse would wrongly refuse or accept a re-sign head. Pinned by `internal/planglyph/resign_test.go`, which runs plans with language `csharp` (lines 33-92). A `ParseMintedID` that returned an error under csharp would turn accepted arrows into `resign-head-mismatch` and fail those rows.
3. **`rename-namespace-pair` gated on `slashFreeSelfNamesNoPath`** (`validate.go`). It stops a `git mv` of a path that does not exist. Pinned by `TestValidate_RenameNamespacePair` (`validate_test.go:2034+`): with the flag dropped from the csharp kind, its "a namespace pair is refused" row (want 1) would fail.
4. **`ParseMintedID` in the `TargetHolds` fallback** (`targetdirs.go`). No test pins it, and none is needed. Under the csharp kind it repeats `ParseRef`'s own parse. Under other kinds it now drops a C# fallback that only fed failure-trace matching, which is diagnostic and lands no code. No finding.
5. **Alphabet scan** (`alphabetscan_enforcement_test.go`). It is the guard test itself. Its `Detector` subtest holds a C# fixture row, which meets D5's acceptance criterion.
6. **`glyph-malformed` hint** (`otherAlphabetsHint`). This is advisory wording, not critical. It is still covered by the go and python rows of `TestValidate_GlyphMalformed` (`validate_test.go:2408-2423`).
7. **D16 TypeScript lens set.** Not critical. The existing per-layer subtest of `TestConfigTemplate_DecodesAndIsSelfConsistent` (`config_test.go:494+`) loads `lens_set: typescript` over the base at tier0. The added presence loop sits inside that test, not in a new one.

**Narrow-test check:** The diff adds no narrow test that one broad test could hold.
- The python case of the hint is a loop row inside `TestValidate_GlyphMalformed`.
- The `Detector` and `EveryRowAlphabetButGoIsScanned` checks are subtests of the one scan test.
- The lens-set presence loop is inside the existing template test.
- None is tautological: the expected values are literals.

**Findings:** none.

Tool calls:
1. grep of the batcher, planparser and planglyph tests for re-sign, `rename-namespace-pair` and `resign-head-mismatch` coverage. My context had not read the tests covering the changed boundary and re-sign code.
2. Read of `cost_test.go:255-290` and the language column of `TestValidate_RenameNamespacePair`, to confirm which rows run under csharp and go.

No throwaway repositories created.
