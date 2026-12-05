# Relevant files

- `internal/gateslot/config.go` — declares and validates `gate.scoper`, the per-scoper red-first and narrowing maps, and `farm.toolchains`
- `internal/gateslot/tiers.go` — tier fields, the counter and `results` validation the pytest counter joins
- `internal/gatecli/scope.go` — the scoper dispatch branches D1 moves into a table
- `internal/gatecli/dotnetscope.go` — turns a dotnet scope into per-tier targets; the model for the python scope
- `internal/gatecli/counters.go` — the go-json and vstest counters and the TRX results reader
- `internal/gatecli/redfirst.go` — red-first's entry and the unsupported-mode pass
- `internal/gatecli/redfirstdotnet.go` — the checkout-mode red-first that D4 reuses
- `internal/gatecli/farmroute.go` — maps a scoper to its farm language
- `internal/dotnetimpact/doc.go` — the dotnet derivation's rules, the model for the python package
- `internal/loomshed/redfirstgate.go` — the red-first gate that wraps `lym gate red-first`
- `internal/loomshed/citations.go` `isMemberGlyph`, `qualifiedSymbol` — the record citation check that D9 teaches `.py`
- `internal/farmwire/dependency.go` `Language`, `Languages`, `cacheLayouts` — the farm's language list and dependency layouts
- `internal/farmlisten/language.go` `hubLanguage`, `hubLanguages` — the hub side's language seam: toolchain, dependencies and archive
- `internal/farmserve/dotnet.go` `dotnetLanguage` — the farm side's .NET row, the model for the python row
- `internal/shellguard/rows.go` — the shell guard's rows, with the python row and the source-file list D10 extends
- `docs/dotnet-hub.md` — the hub setup guide the Python one sits beside
- `docs/gate-farm.md` — the farm doc naming each language's toolchain
