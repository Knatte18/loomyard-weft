Fixed all the listed failures in one `fix:` commit. Each was a test that lagged an intended change, so no product code changed.

- `farmwire` `TestDecodePairing/FieldNames`: added `results_config,omitempty` to the expected `RunRequest` field names.
- `langtable` `TestShipped_RowsKeepTheGateFactsOfEachLanguage/rust`: the expected gate now has `FarmLanguage: "rust"`, since the row owns a farm block.
- `langtable` `TestParse_RefusesAMalformedTable/AnUndeclaredDependencyKind`: the undeclared kind it feeds the parser is now `gem-lock`, since `cargo-lock` is declared.

`lym gate test --gate darn-write` exits 0. Its tier1 skipped `TestNextestJUnitContract` because `cargo` is not on PATH on this machine.

Left: nothing from the report.
