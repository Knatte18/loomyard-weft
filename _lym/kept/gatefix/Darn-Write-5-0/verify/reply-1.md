Fixed, both committed; `lym gate test --gate darn-write` now passes (tier1 and guard tier0 green).

- `TestPlanTierRuns` (none scoper planned a vet run): the card vet run had lost its go-packages condition.
  A `vetsCardTagTiers` field on the `go-packages` entry of `scopeKinds` in `internal/gatecli/scopekind.go` now gates it, so only that kind plans the run.
- `TestToldGeometryInvariant_AllowlistOnly`: added `internal/langtable` to `landingshedAllowedImports` in `internal/landingshed/seam_enforcement_test.go`.
- `TestGofmt_ModuleFilesAreFormatted` (caused by an earlier commit, found on the re-run): `lym loom fmt` fixed the import order in `internal/landingshed/finalize.go`.

Left: none.
