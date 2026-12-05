```yaml
lens: code-correctness
outcome: reported
```

Task: run each function and branch the diff adds or changes, using concrete inputs, to check that it is correct.

**Functions and branches checked**

- **`langtable.Parse`, `farm_from` resolution loop** (`internal/langtable/langtable.go:443-457` plus the diff's new loop).
  - Ran `farmRows`: `user` comes before `owner` and names it. `table.rows[i]` lines up with `file.Languages[i]`, because every row is appended in order or the parse returns early. `owner.ownsFarm()` is true, and `user` takes the owner's block and the name `owner`. Correct.
  - Ran `none` naming `go`: it resolves to `go`. Correct.
  - Ran a chain, A naming B and B naming C. B's `FarmLanguage` is C, not B, so B does not own a block and A is refused. Correct.
  - Ran a self-reference with no block: refused. Correct.
- **`parseRow`, a row with both a block and `farm_from`**: refused. Correct. A row with `farm_from` but no block returns early and is resolved later. Correct.
- **`parseFarm`**:
  - `programs: []` and `[""]` are refused. Correct.
  - `program_path` values `""`, `"."`, `"../x"`, `"/x"` and `"bin/"` are all refused by `fs.ValidPath` or the `"."` check. Correct.
  - `run_settings` values `"=1"` and `"X"` are refused, and `"X={cache}"` is refused. Correct.
  - `version_pattern: ""` is refused, but the message is wrong (finding 1).
- **`Farm.Settings`**: home `/h`, temp `/t`, root `/r`, toolchain `/bin/tool`. The replacer makes a single pass, so a value that itself contains a placeholder is not expanded again. Correct.
- **`Table.FarmLanguages` and `FarmOf`**: on the shipped table they give `[go dotnet]`. `FarmOf("none")` and `FarmOf("python")` both report false. Correct.
- **`farmwire.LayoutOf` and its methods**: the go-sum and nuget-lock layouts match the removed `cacheLayouts` entries. Under `none`, `HeldFiles` gives `nil, false` and `IsDependencyFile` and `IsHeldMarker` give false. Correct.
- **`farmlisten.hubLanguageOf`**:
  - `"go"` gives the go-env toolchain and the go-sum kind. `"dotnet"` gives the dotnet-sdk toolchain and the nuget-lock kind.
  - `"python"`, `"none"`, and any name looked up in an empty table all return the same error text as before. Correct.
- **`goEnvToolchain.callerToolchain` and `dotnetSDKToolchain.callerToolchain`**: `program` is `Programs[0]`, which is `"go"` or `"dotnet"` as before, and the language is passed through. When `runToolchain` fails, the error is returned. Correct.
- **`keepsDistributionEntry` and `dependencyProgram`**: unchanged logic, only moved. Correct.
- **`WorktreeDependencies`, `DependencySource.Archive`, `DependencyProgram`, `CallerToolchain` and `writeToolchainRoot`**, each given the new table argument:
  - For an unknown language each gives the same error as before, and `DependencyProgram` gives `""` as before.
  - `writeToolchainRoot` reads `h.opts.Languages`. Both production constructors set it (`gatecli/farm.go:153` and `farmkit.go:76`). Correct.
- **`moduleArchive` and `packageArchive`**: each now uses its own kind's layout. This matches the base for the go and dotnet languages that reached them. Correct.
- **`noDependencies.archive` on the hub side**: returns an error that names the deps. It is unreachable, because `worktreeDependencies` returns nil. Correct.
- **`farmserve.farmLanguages` and `servedLanguages`**:
  - For the shipped rows, `go` gets `goEnvToolchain`, `goSumDependencies` and the go-sum layout. `dotnet` gets `dotnetSDKToolchain`, `nugetLockDependencies` and the nuget-lock layout.
  - The order is go then dotnet, the same as `farmwire.Languages()` at base, so the Hello toolchain order is unchanged. Correct.
- **`language.cacheDirNames`**:
  - go gives `[gocache, gomodcache]`, the same as base.
  - dotnet gives `[] + [nugetpackages]`, the same set as base.
- **`language.runSettings`**:
  - go gives GOCACHE, GOMODCACHE, GOPROXY, GOENV, GOSUMDB, GOTOOLCHAIN and GOTELEMETRY: the same set as base, with no repeated name.
  - dotnet gives DOTNET_ROOT, NUGET_PACKAGES and the 11 block entries. `{temp}/nuget-http` equals the base's `filepath.Join(temp, "nuget-http")`, because `lymtemp.Dir` is absolute with no trailing slash. Same set.
  - Only the order changed, and `FinalEnv.Set` has no repeated names, so the order has no effect. Correct.
- **`language.goFlags`**:
  - go gives `[-mod=readonly]`.
  - dotnet gives an empty, non-nil slice where base gave nil. `FinalEnv` checks `len(f.GoFlags) &gt; 0` (`gaterun/finalenv.go:35,49`), so the result is the same.
  - The runner's `append` onto the shared block slice cannot write into it: yaml.v3 decodes a slice with cap == len, so the append reallocates. Base aliased its package variable the same way. Correct.
- **`language.prebuilds`, `systemPackages`, `validVersion`, `binaryIn` and `pathProgram`**:
  - Prebuilds are go true and dotnet false.
  - System packages are go `[]` and dotnet `[libunwind8 libicu-dev]`, in base order, and `provisionPackages` gives the same output.
  - The version patterns match the removed literals byte for byte. A single-quoted YAML string keeps the `\.` as written.
  - `binaryIn` gives `root/bin/go` and `root/dotnet`, and `pathProgram` gives `go` and `dotnet`. Correct.
- **`language.cacheItems`**: go gives the build cache's file items and then the module items, in base order. A failure in either walk is returned. Correct.
- **`missingDependencies`**: a dep whose language is `"python"` is missing, and a go dep falls through to the go-sum layout. Correct.
- **`receiveDependencies`**: `lang.layout` is the dotnet layout for a stream whose language is dotnet. Correct. A `none` kind is the exception (finding 2).
- **`toolchainVersions`, `removeToolchainStaging`, `prepareInstallDirs` and `ramRoot.cacheItems`**: each walks `servedLanguages()` in place of `farmwire.Languages()`, the same set. Correct.
- **`gatecli.farmTable`**: with `Scoper ""` it returns the shipped table, which matches `farmLanguage`'s Go fallback. Otherwise it returns `cfg.Languages`, which `gateslot.Load` always sets. Correct.
- **`gatecli.farmPrograms`**:
  - `Scoper ""` gives `[go]`, as at base.
  - The `none` hub with toolchains `[dotnet]` gives `[go dotnet]`.
  - A toolchain naming `none` or `python` is skipped, as at base.
  - A toolchain naming `go` on a go hub gives the duplicate `[go go]`, as at base. Correct.
- **`farmExtraToolchains`, `farmDependencies`, `worktreeTree.Dependencies` and `worktreeTree.Toolchain`**: each passes the table through. A language that cannot be read only logs a warning, as before. Correct.
- **`farmBar` on a parsed row with no farm language**: `farmLanguage` gives `""`, so the run stays local with the existing reason. Correct.

**Findings**

1. **LOW, design**, `internal/langtable/langtable.go`, `parseFarm` (diff 007, lines 298-300).
   - A block with an empty `version_pattern` is refused, but the message reads `its farm version_pattern "" does not compile (&lt;nil&gt;)`.
   - An empty pattern compiles, so `err` is nil. The refusal states a false cause and prints `&lt;nil&gt;`.
   - Fix: give the empty case its own message, such as `its farm version_pattern is empty; want a regular expression of a toolchain version`.
   - Evidence: `versionPattern, err := regexp.Compile(spelled.VersionPattern); if spelled.VersionPattern == "" || err != nil { ... "(%v)" ..., err)`.
2. **NIT, design**, `internal/farmserve/language.go`, `noDependencies.cache` (diff 003, lines 656-657), read with `internal/farmserve/dependencies.go:51`.
   - The `none` kind's cache is `""`. If a dependency stream arrives for a language of that kind, `receiveDependencies` calls `os.MkdirAll("")`. That fails with `mkdir : no such file or directory` before the `is no &lt;lang&gt; dependency file` check runs, so the error is misreported.
   - No shipped row has `dependencies: none`, and the hub's `noDependencies` never sends, so nothing reaches it today.
   - Fix: refuse a stream for a kind with no cache up front, or document `cache` as never called for this kind.

No throwaway repositories created.

Tool calls:
1. Read the `langtable.Parse` body and `Table.Lookup` to check that `table.rows[i]` lines up with `file.Languages[i]`. Read the `farmlisten` and `gatecli` test constructors of `Options` that lack `Languages`. Read `gaterun.FinalEnv`'s handling of an empty `GoFlags`. The manifest did not cover the base of `Parse`, the test constructors, or `finalenv.go`.
