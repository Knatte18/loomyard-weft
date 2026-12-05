```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens, tracing each function and branch the diff adds or changes with a concrete input.

**Functions and branches traced**

- `langtable.Parse` with empty input: `Decode` returns `io.EOF`, which is tolerated, then "no row" is refused. Correct.
- `Parse`, unknown key in a nested `files` or `narrowing` map: yaml.v3 `KnownFields` applies recursively, so it is refused. Correct.
- `Parse`, a file of two YAML documents (`---`): only the first document is decoded and the rest is silently dropped. Minor (finding 1).
- `Parse`, a duplicate name, or a shared source extension within one row (`[.go, .go]`): the duplicate row is refused. For the repeated extension, `sourceOwners` names the same row twice in the error. Practically harmless and not reachable from the shipped file. Correct enough.
- `parseRow`, a missing kind (`extras` absent) gives `""`: `kindNamed` refuses it. Correct.
- `parseRow`, `narrowing: {}`: the extension `""` fails `extensionPattern`, so it is refused. Correct.
- `Table.Lookup`, `Names` and `SourceExtensionsOf` on the zero `Table`: they return a zero row with false, an empty list and nil. Correct.
- `englishList` with one name returns the name. Zero names would panic, but `Parse` guarantees at least one row. Correct.
- `Config.Language` with `Scoper` `"go"` and a zero `Languages`: it returns the zero row. Every production `Config` comes from `decodeConfig`, called only by `LoadConfig` with `Shipped()` (grep showed no other `Scoper:` construction in production). Correct.
- `RedFirstMode`, `GoExtras` and `NarrowingTrusted` for go, none, dotnet and python: they return the same values as the old rows, and the narrowing logic is unchanged apart from the field names. Correct.
- `buildcache.Trim`:
  - With `none`, the entry is `{}`, so `locate == nil` and it reports Skipped.
  - With the zero row, the result is the same.
  - With go, it locates and trims as before.
  - Correct.
- `sourceFilePatternOf(Shipped())`: the alternation holds the same set in a different order. Order does not matter in a full-word group followed by a word-end class: `ya?ml` against `yaml`, and `cs` against `csproj`, still resolve through backtracking. Correct.
- `FixCap.isBuildConfigPath`:
  - `go.mod`, `go.work`, `x.csproj` and `Directory.Build.rsp` are refused.
  - `a.fsproj` passes, as before.
  - With a zero `Languages` table, go.mod would pass, but every call site passes `Shipped()`.
  - Correct.
- `computeOverlap` with `a/.go`, `a/x.go` and `a/x.gox`: `path.Ext` agrees with the old `HasSuffix(".go")` on each. Correct.
- `owningPackageDir` and `holdsSourceFile`:
  - `x.go` under `testdata`: the cut climbs, as before.
  - A directory holding `.go` stops the climb, as before.
  - An empty extension list climbs to root, but `e.cfg` is always a loaded config.
  - Correct.
- `runRedFirst`:
  - none: `run == nil` exits Unjudged, as before.
  - go-overlay: `goModuleOf` reads the module before the diff, and its error message is unchanged.
  - dotnet-checkout: no module is read and `dotnetRedFirstCall` gets the same fields.
  - Correct.
- `computeScope`:
  - Python `--card` is reset by `CardAsDiff`, then the computed form runs, as before.
  - The whole kind with `--card` calls `readCards`: it refuses an unknown card or a missing plan, as `cardPackages` did through `readCards`. The dropped `CardPackages` is a pure computation.
  - The whole kind with `InertPaths` takes `noneScope`, and the card form skips it, as before.
  - go-packages gets `cardModules` through `goPackagesScope`.
  - Correct.
- `tier0BaseScope` and `narrowDiffOnlyTiers`: `narrowsAllForm` is set only for go-packages, which matches the old `== ScopeGoPackages`. Correct.
- The `planTierRuns` guards refusal: `guardsWayForwardSetsScoper` is set only for whole, which matches the old `!= ScopeWhole`. The `vetsCardTagTiers` entry is go-packages only. Correct.
- `run.go` closing lines: only dotnet sets `closingLines`, as before. Correct.
- `farmLanguage`:
  - `""` gives go, as before.
  - go, none and dotnet are unchanged, and python gives `""`, as before.
  - A table row the map does not name now gives `""` (kept on this machine) instead of the old fallback to go for an unknown name. This is reachable only for a row added to the table without a map entry, and it fails safe. Correct as behaviour; whether the map belongs in the code at all is the handler's PATTERN question.
- `hubUpkeepCall` and `hubCacheTrim`, and the cleanupcli build cache segment: each takes `cfg` from `LoadConfig`. Correct.

**Findings**

1. NIT, design. `internal/langtable/langtable.go:298-303` (`Parse`): a table file holding more than one YAML document is decoded only up to its first document, and the rest is dropped without a refusal. A fact placed after a stray `---` would read as absent. Evidence: `decoder.Decode(&file)` is called once, and `io.EOF` is the only tolerated outcome; no second `Decode` checks that the stream is exhausted. Fix: after the first decode, call `Decode` again and refuse anything but `io.EOF`.

No other correctness defect found. Every changed branch keeps the old behaviour for the go, none, dotnet and python rows.

**Tool calls**

1. A grep for `decodeConfig(`, `Scoper:` and `.Scoper =` in production Go files, to confirm that no production `gateslot.Config` is built without `Languages`. My context had only the partial `gateslot.Config{` grep.

I created no throwaway repositories.
