All failures in the report are fixed, in one `fix:` commit. None is left.
`lym gate test --gate darn-write` passes, and `lym loom lint-comments` reports nothing.

Commit `99412d148` judges each plan ref by its own file's language, and its spec changes say so.
The failing tests still expected the plan's language to decide, so they changed, and no production code did.
No assertion was loosened.

One point to check: that commit's message says "A plan that names files of one language alone keeps its checks unchanged".
That does not hold for a `csharp` or `python` plan or hub naming only Go files: the Go checks now run there, as the changed specs describe.

- `TestCheckExportName`: a `.go` file unit under `python` now expects `handle-malformed`; a new row under `none` expects no finding.
- `TestCardTargetDirs`: a `.go` path under `csharp` now expects `NamesGo` true; `none` still expects false.
- `TestCheckHandleMalformed_FileUnitRule`: the `csharp` row now expects one finding.
- `TestValidate_Findings`: the `csharp` Verify row now expects `verify-package-missing`.
- `TestGlyphChain_CallerCoverage`: the `csharp` deleted-package row now expects the delete-before-reference site.
- `TestDoneCheckVerdicts_Rules` (all partitioned and ambiguous cases): the fake candidates now carry a Go glyph,
  since the code reads the candidates' own language; the assertions are unchanged.
- `TestNewPartsGate`: a Go file unit now fails under `python` and passes under `none`.
- `TestValidatePlan_CardChecks`: the `csharp` case creating a Go test file now expects `test-tier-unstated`.
- `TestLanguageLiterals_StayInTheTableAndItsAdapters`: removed the stale `exportname.go` entry.
