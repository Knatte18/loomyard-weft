```yaml
lens: walkthrough
outcome: reported
```

# Walkthrough lens report: language-as-config

Six findings, two of them BLOCKING (D6 and D3); the rest are MEDIUM or LOW.

## Findings

### BLOCKING: D6 and its criterion
**Summary:** the scan matches row names as string literals, so it cannot pass on the tree this task leaves.

**Evidence:**
- The rows are named `go` and `none`, and `none` is also the shared kind name D3 uses.
- 70 non-test Go files hold a `"none"` literal, almost none of them about languages.
- `"go"` is a literal in about 11 files outside the language packages that only run the go tool for lym itself. Examples are `internal/hardencli/cli.go`'s `exec.Command("go", "run", "./tools/deploy", ...)`, `internal/areacli/geometry.go`'s `goTool = "go"`, `internal/shedrun/seed.go`'s `DriverGo = "go"`, `cmd/testtiming/*`, `internal/battencli/cli.go` and `internal/testkit/lymbin`.
- The out-of-scope exemptions name only `testcover`, `failuretrace` and the two module-path reads.
- Walking the criterion: the scan collects every `"none"` and `"go"` literal and fails on the unchanged tree. Its stated purpose, catching a language added by a branch in a caller, is lost under that noise.
- Scanning extensions and build-config names alone, with an exempt set for lym's own go-tool callers, would meet the purpose.

### BLOCKING: D3's criterion on an extra row with shared kinds only
**Summary:** the test cannot hand its parsed table to the consumers.

**Evidence:**
- D1 has every consumer read the one table embedded in the binary, as `gateslot.LookupScoper` reads the package-level `scoperRows` today.
- The test parses a table with an extra row. The next step, the gate's scope, red-first, farm route and plan-language checks, never receives that table; they read the embedded one, where the row does not exist.
- So the end state, "each treats that row as it says", is never reached.
- The decision has to say how a table reaches the consumers: a table value passed through the call chain, or a seam that PATTERN-test-only-code allows. A global swap only tests call is the kind of production code that pattern forbids.

### MEDIUM: D2 and D5 (also D7)
**Summary:** today's `none` row borrows Go's farm language, which a per-row farm block cannot express.

**Evidence:**
- `scoperRows` gives `none` `FarmLanguage: farmwire.LanguageGo`. That is a reference to the Go language, not a farm block of its own.
- Under D2, a farm block is the data itself (programs, version pattern, cache directories, settings), and D7 has the server "run exactly the rows carrying a farm block".
- Walking it: to keep `none` unchanged (D5), the `none` row needs a farm block. That makes `none` a farm language of its own, listed in `farmwire.Languages`, with its own toolchain directory and caches. The server's languages then become go, dotnet and none, which differs from today's go and dotnet, and the toolchain data is copied.
- The other way, `none` gets no farm block and its tiers turn local, also breaks D5.
- The fix is for a row to name another row's farm block or farm language.

### MEDIUM: D3 (farm server side)
**Summary:** the farm server's `DOTNET_ROOT` is code, and D3 gives the server no toolchain registry to hold it.

**Evidence:**
- Research found the dotnet `runSettings` derives `DOTNET_ROOT` with `filepath.EvalSymlinks` of the program.
- D2 makes the server's run settings data with placeholders for home, temp, RAM root and toolchain. D3 puts the toolchain kind only on the hub side, and keys the server's registry only by dependency kind.
- Walking dotnet: the server fills a toolchain placeholder with the program path. `DOTNET_ROOT` needs the symlink-resolved directory, which no placeholder produces and no server-side kind computes, so the dotnet setting changes, against D5.

### MEDIUM: D5 (sites with one global list, and commentlint)
**Summary:** "each site reads its row" changes results where today's list applies to every language, or where today's check is Go-only.

**Evidence:**
- `internal/landingshed/fixcap.go` holds one global `buildConfigNames`. It includes `go.mod`, `Makefile` and `gate.yaml` and applies `.csproj`, `.sln`, `.props` and `.targets` in every hub. Reading only the hub's row would stop a Go hub from treating `.csproj` as build config. `Makefile` and `gate.yaml` belong to no row and would be dropped.
- The shell guard is called a union, but its pattern also carries non-language extensions (`md`, `ya?ml`, `toml`, `sh`, `ps1`). It is extension-based, so the row's `go.mod` must become the extension `mod`. The record does not say these stay.
- `internal/commentlint/diff.go` filters on `.go` today. Taking "the marker from the row of the file's extension" would start linting `#` comments in `.py` files (and `//` in `.cs`) once those rows carry a marker. That is a new result for python and dotnet hubs, which D5 says stay unchanged.
- The decision should name per site which of three readings applies: the union of all rows, the hub's row only, or the row of the file's extension. It should also say that the non-language entries stay where they are.

### LOW: D3 (held-file layouts)
**Summary:** the record puts the held-file layouts in the farm server, but they live in `farmwire` and both sides use them.

**Evidence:** `farmwire/dependency.go`'s `cacheLayouts`, `HeldFiles`, `IsDependencyFile` and `IsHeldMarker` serve both farmlisten and farmserve. A dependency-kind registry placed only in farmserve would leave the hub's calls without a seat.

### LOW: D7
**Summary:** "the tables are always the same file" holds only when a farm server binary sits beside lym.

**Evidence:**
- `farmlisten`'s `update` returns false and sends nothing when `FarmBinary` is `""`. The farm then takes runs on its own build.
- `selfexec.FarmBinary` resolves a path for every production lym, so the gap is only under a test binary.
- This does not break the purpose in production; the sentence should state the condition.

## Decisions walked

- **D1, held:** a plan with `language: csharp` matches the dotnet row through its glyph name `csharp`. `gate.scoper: dotnet` matches its row by name.
- **D2, broken:** the `none` row's farm block (finding above).
- **D3, broken:** the extra-row test cannot reach its consumers, the dotnet server settings have no kind, and the held-file layouts sit in the wrong package (findings above).
- **D4, held:** a tier with `counter: go-json` in a dotnet-tests hub still validates and routes, and `farmroute`'s counter check is unchanged.
- **D5, broken:** a `.csproj` change in a Go hub under fixcap, and a `.py` file under commentlint (finding above).
- **D6, broken:** the scan on today's tree fails on the `"none"` and `"go"` literals (finding above).
- **D7, held in production:** a hub on a new build with a farm on an old build gets the build sent and marked down, then runs on the shared table. The test-binary gap is the LOW finding.
- **D8, held:** the dotnet row's glyph `csharp` passes quarry v0.4.0's parse, and the python row with no glyph is skipped.
- **D9, held:** `python-red-first` adds the `python-checkout` kind to langtable's closed set and its registry entry in the gate. Its registry test then passes.
- **D10, held:** the review check of the docs and the glossary line.

## Tool calls

1. Grepped `"none"` and `"go"` literals in non-test Go files and the `FarmBinary` setter: my context lacked the size of the D6 scan's literal surface and how the farm binary is set.
2. Grepped `internal/gatecli/farm.go`'s `farmBinary`, the `"go"` literals in areacli, shedrun and hardencli, and commentlint's extension filter: my context lacked what those literals are and which files commentlint lints today.
3. Read `selfexec.FarmBinary` and fixcap's use of its lists: my context lacked when the farm binary is empty and whether fixcap's lists apply to every hub.
