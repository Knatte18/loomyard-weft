```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

The Design decisions bullet covers the full set. My search found three non-test maps keyed by `Language`, and the bullet names all three:
- `languages` in `internal/farmserve/language.go:41`
- `cacheLayouts` in `internal/farmwire/dependency.go:61`
- `hubLanguages` in `internal/farmlisten/language.go:33`

`scoperLanguages` in `internal/gatecli/farmroute.go:106` is keyed by scoper string, not by `Language`, and the bullet names it separately.

The sites that iterate `farmwire.Languages()` are all in farmserve: `language.go:60`, `trim.go:129`, `serve.go:439`, `provision.go:355` and `provision.go:484`. They all depend on the one list entry the bullet now names. No other site needs a row of its own.

Unchecked: F2 (a decision-class finding, outside the fixer's surface).

Tool calls:
1. One `grep` over non-test Go files in `internal` for `map[Language]`, `map[farmwire.Language]` and `Languages()`. This re-ran F1's own search for the set of tables and iteration sites, which my context lacked.

No throwaway repositories created.
