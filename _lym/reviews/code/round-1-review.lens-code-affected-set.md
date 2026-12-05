```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: I traced what the diff's changes force outside the lines it touches. Every member of each set is covered except one: the `farmTable` fallback against PATTERN-language-table, reported below.

**Per change: the set found, covered or not**
- **`farm_language` key removed and `Gate.FarmLanguage` now resolved by the parser.** Its readers are `languages.yaml` and `docs/languages.md`, both updated. Another reader is `farmroute.go:144` `farmLanguage`, which reads the resolved field. The tests are `farmroute_test.go` and `langtable_test.go`. There is no stale `farm_language` in docs, specs or Go code. Covered.
- **`farmwire.Languages()`, `LanguageDotnet` and `Language.Program()` removed.** Searching the Go and markdown files finds no remaining reference; test callers now use `farmwire.Language("dotnet")`. Covered.
- **`Language.HeldFiles/IsDependencyFile/IsHeldMarker` became methods of `DependencyLayout`.** The callers are farmlisten `lackingDependencies` and `packageArchive`, and farmserve `receiveDependencies` and `missingDependencies`. The other references are the doc paragraph in `farmwire/doc.go` and `dependency_test.go`. All are updated. Covered.
- **`CallerToolchain`, `WorktreeDependencies`, `DependencyProgram` and `writeToolchainRoot` take a table, and `DependencySource.Languages` and `Options.Languages` are new.** I checked every production constructor: `gatecli/farm.go:153`, `farmattempt.go:156` and `farmkit.go:76`. The test callers are `farmattempt_integration_linux_test.go`, `provision*_test.go` and `dependencies_test.go`. All set the table. Covered.
- **farmserve `language` interface became a struct pointer fed by `servedLanguages`.** The callers are `provision.go` (`state`, `removeToolchainStaging`, `toolchainVersions`, `provisionPackages`), `serve.go` `prepareInstallDirs`, `trim.go`, `runner.go`, `dependencies.go` and `runsession.go:200`. The tests are `findtoolchain_test.go`, `trim_test.go`, `rootprep_linux_test.go` and `language_test.go`. All are updated. Covered.
- **`validGoVersion` moved to `export_test.go`.** No other reference remains. Covered.
- **Kind registries added.** `docs/languages.md` (kinds table, Adding a kind) and `pattern/PATTERN-language-table.md` list `hubToolchains`, `serverToolchains`, `dependencyLayouts`, `hubDependencyKinds` and `serverDependencyKinds` at the right files. The coverage tests exist in farmwire, farmlisten and farmserve. Covered.
- **farmserve `doc.go` Languages section and farmlisten/farmserve file headers.** They were rewritten. The remaining Go paragraph (`bin/go`, its caches) still holds. I searched for "language seam", "Go and .NET" and "languages a farm runs" and found no stale wording in docs, package docs or pattern files. Covered.
- **langtable imports `io/fs`.** `TestLeafInvariant_StandardLibraryAndYAMLOnly` admits the standard library. Covered.
- **The `farmTable` fallback to `langtable.Shipped()` in gatecli against PATTERN-language-table.** Not covered: see the finding.
- **Commit messages and departures.** No commit in the range carries a `Pattern-Departure:` or `Loosened-Check:` trailer. The `AnUnknownLanguage` row dropped from `TestHeldFiles` still has its behaviour checked by farmserve `TestMissingDependencies` row `EveryDependencyOfALanguageTheFarmDoesNotRunIsMissing` and by farmlisten `hubLanguageOf`. So it is not a loosened check. Covered.
- **Declared PATTERN changes.** My directive declares none, so nothing to check. Covered.
- **Stencil wording.** No stencil is touched. Not applicable.

**Findings**

1. **BLOCKING — design (the repository's own rules)**
   - Location: `internal/gatecli/farmroute.go:147-153` (`farmTable`).
   - Summary: `farmTable` returns the package-level `langtable.Shipped()` for a config with an empty `Scoper`. That makes a gate-side decision site read a package-level table, which PATTERN-language-table forbids.
   - Evidence: `pattern/PATTERN-language-table.md` says "A consumer that loads the hub's gate config reads the row through the config that load returns. No decision site reads a package-level table, so a test hands a consumer a table it parsed itself." The only new exemption is the farm server bullet, which does not cover the gate side. The diff piece `006-internal-gatecli.diff:205-210` shows `if cfg.Scoper == "" { return langtable.Shipped() }`.
   - What feeds it: `farmTable` feeds `farmPrograms`, `CallerToolchain`, `WorktreeDependencies`, the listener's `Options.Languages` and `worktreeTree.languages`.
   - Fix: read `cfg.Languages` alone. A code-built config, as in a test, is then handed a table it parsed itself, or sets `Scoper`.

**Tool calls**
1. A search of the Go, markdown and YAML files for removed symbols and the `farm_language` key: the manifest held no repo-wide reference search.
2. A search of docs, farm package `doc.go` files and pattern files for stale farm-language wording: the manifest did not cover these files' remaining text.
3. A search for tests that enforce PATTERN-language-table and for readers of `FarmLanguage`: I needed the enforcing tests and readers outside the diff.
4. A read of the matching lines in `gateslot/config_test.go` and `langtable/leaf_enforcement_test.go`: to confirm the import cap admits `io/fs` and that no config test asserts `farm_language`.

I created no throwaway repository.
