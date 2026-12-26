All failures in the report are fixed in one `fix:` commit, and none is left.

- `TestLoadConfig_DropsIgnoredEntriesWithAWarning` (retired farm keys row): `cmp.Diff` panicked on the unexported `Config.viewedFrom`.
  The shared `equateEmpty` options now compare it, through `cmp.AllowUnexported(Config{})`.
- `TestLanguageLiterals_StayInTheTableAndItsAdapters`, `go.mod`: `goModFile` and `outsideGoModules` moved unchanged from `internal/gatecli/tierlanguage.go` to `gomodule.go`,
  which is already exempt for the Go module reads of the go-packages scope kind.
- The same test, `Cargo.toml`: `literalExemptions` now lists `internal/rustimpact/`, the code behind the rust-crates scope kind,
  which `pattern/PATTERN-language-table.md` allows to spell a row's file names, as the other impact packages do.

`lym gate test --gate darn-write` passes, and `lym loom lint-comments --base 0d5342253d8f51c1a2ada235d12ed57198135aac` reports nothing.
