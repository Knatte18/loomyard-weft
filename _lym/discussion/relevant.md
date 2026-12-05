# Relevant files

- `internal/gateslot/scoper.go` `ScoperRow`, `LookupScoper`, `NarrowingTrusted` — today's partial language table, which the language table replaces
- `internal/farmlisten/language.go` `hubLanguage`, `hubLanguages`, `DependencyProgram` — the hub side's per-language farm seam, keyed by farm language
- `internal/farmserve/language.go` `language`, `languages`, `missingDependencies` — the farm server's per-language seam, mostly data fields
- `internal/planparser/reviewclass.go` `sourceExtensions`, `testFileMatchers`, `IsTestFile`, `PlanLanguage` — the plan's per-language extension and test-file maps
- `internal/farmlisten/update.go` `update` — the hub sends its own farm server build to a farm running another, so both share one table
- `internal/languageconfig/doc.go` — the existing hub-wide `language` module, holding skills and rename tools only
- `pattern/PATTERN-config-layers.md` — open maps replace entries whole across layers, the ground for no hub override
- `pattern/PATTERN-code-conventions.md` — the no-hard-coded-language rule the table serves
- `pattern/PATTERN-sole-parsers.md` — the list the table's parser joins
