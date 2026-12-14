```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change, I listed what reads, calls or describes it and checked that the diff left it right.

**What each change affects**

- **`hubToolchains` and `hubDependencyKinds` gain the rustup and cargo-lock entries:**
  - Registries, `farmlisten/doc.go`, `docs/languages.md` and `docs/gate-farm.md`: covered.
  - The exported `CallerToolchain` doc (`provision.go:57-71`) still lists each kind's read and omits rustup: **not covered** (F1).
  - The `writeToolchainRoot` doc (`provision.go:188-194`) still lists each kind's distribution and omits rustup: **not covered** (F1).
  - The exported `DependencySource.Archive` doc (`dependencies.go:376-386`) still lists each kind's archive and omits cargo-lock: **not covered** (F1).
- **`serverToolchains` and `serverDependencyKinds` gain the rustup and cargo-lock entries:**
  - Registries, `farmserve/doc.go` and the `language.go` calls into `prepareRun`, `markHeldDependenciesUsed` and `cacheItems`: covered.
  - `trim.go:31` says `itemModuleDir` is "a Go module or a NuGet package version", but cargo-lock crate directories are now that item kind (`farmserve/rust.go` `cacheItems` through `dirItem`): **not covered** (F2).
  - `trim.go:56` (the `cacheItem.lastUse` comment) says "an extracted dependency is marked when extracted", while a crate's use is now also marked by `markUsed`: **not covered** (F2).
- **`dependencyLayouts` gains cargo-lock (`CrateDir`, `CrateChecksumName`):**
  - Both ends' use, `TestHeldFiles`, `TestIsDependencyFile` and the `farmwire` doc: covered.
- **`RunRequest.ResultsConfig`, `ResultsConfigEnv`, `JUnitFilePlaceholder`, protocol 13 to 14:**
  - The `pairing_test` field list, `runRequest`, the runner integration test, `farmwire/doc.go`, `farmserve/doc.go`, `farmattempt` and its test, `farmdoc.go`, `countersdoc.go` and the docs: covered.
  - Older-peer handling falls under the protocol-version hold and needs no edit.
- **`ResultsFileStaysLocal` removed from the nextest declaration:**
  - Its readers are `farmroute.go:171`, which carries the fact, and `farmcore.RunBar`, which reads only the fact. Both are still right.
  - The `BarResultsFile` reason text (`farmroute.go:207`) is generic and still right for VSTest.
  - The counters doc and both docs drop the "stays local" line: covered.
- **`counterKind.farmResults`:** its only caller is `farmRunRequest`. The local `prepareResults` path (`invocationresults.go:79`) is unchanged: covered.
- **New langtable kinds and the rust farm block:**
  - The literal-scan exemption for `cargolock.go` is added. `farmserve/rust.go` spells no row literal; `config.toml` is not one of the row's base names. Covered.
  - `langtable_test` and the `machinesetup` and `farmPrograms` readers of `Programs`: covered.
- **PATTERN entries:**
  - `PATTERN-language-table` lists registries by name, not by kind, so no edit is forced.
  - `PATTERN-gate-farm` gains no rule; only run settings and dependencies travel.
  - No declared PATTERN changes are listed for this round, so none had to land.
- **Commit messages:** no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer is present, and none is needed. In `7eea3b670`, swapping `cargo-lock` for `gem-lock` in `AnUndeclaredDependencyKind` keeps that test's meaning.

**Findings**

- **F1.** LOW, class `consistency`.
  - Location: `internal/farmlisten/provision.go:57-71` and `:188-194`, and `internal/farmlisten/dependencies.go:376-386`.
  - Summary: the doc comments of `CallerToolchain`, `writeToolchainRoot` and `DependencySource.Archive` list each kind's behaviour (go-env, dotnet-sdk, uv-python and node-dist; go-sum, nuget-lock, uv-lock and npm-lock) and leave out the new rustup and cargo-lock kinds. Each now describes an incomplete set.
  - Evidence: `provision.go` lines 57-71 and 188-194, and `dependencies.go` lines 376-386, as read in context.
- **F2.** NIT, class `consistency`.
  - Location: `internal/farmserve/trim.go:31` and `:56`.
  - Summary: the `itemModuleDir` comment still names only "a Go module or a NuGet package version", and the `lastUse` comment says an extracted dependency is marked only when extracted. cargo-lock crate directories are now `itemModuleDir` items, and their use is marked by `markUsed`.
  - Evidence: `trim.go` lines 31 and 56, and `farmserve/rust.go` `cacheItems` and `markUsed` (diff piece 004).

**Tool calls**

1. A grep of `docs/gate-farm.md` and `farmserve/doc.go` for language lists, plus a read of the `counters.go` field comments and `BarResultsFile` uses. My context had no search of those sites.
2. A read of `farmroute.go:203-212` for the `BarResultsFile` reason text. My context did not show that message.

I created no throwaway repositories.
