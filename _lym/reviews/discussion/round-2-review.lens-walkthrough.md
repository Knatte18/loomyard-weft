```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: one concrete case run through each decision's mechanism, step by step, to check that each end state meets the decision's purpose.

**Decisions walked**
- **D1**, a plan with `language: csharp` joined with a part written `dotnet`: both resolve to the dotnet row, so the join passes. An absent language resolves to go. Purpose met.
- **D1/D3**, the plan check's language resolution through `checkLanguageRecognized`, which must read rows: `internal/planparser` loads no hub config and imports neither `configengine` nor `gateslot`, so no Decision says where its table comes from. Purpose not met (F-W2).
- **D2/D5**, Finalize on a dotnet hub with change `src/A.cs`: the dotnet row has no narrowing source, so `NarrowingTrusted` returns false. On a go hub with `internal/x/a.go`, the source is `.go` with fixture directory `testdata`, so it returns true. Purpose met.
- **D2/D5**, the shell guard's language part on a shell write to `config.yml`: the D2 lists plus D5's fixed entries (`md`, `yaml`, `toml`, `sh`, `ps1`) contain no `yml`. Today's pattern is `ya?ml`. Purpose (no change) not met (F-W3).
- **D2/D5**, the fixer cap on `Directory.Build.rsp`: D5's fixed entries name `Makefile` and `gate.yaml` only. The dotnet row's list names `.csproj`, `.sln`, `.props` and `.targets`. The site's `Directory.Build.` prefix and its `.github` segment are in neither. Purpose not met (F-W4).
- **D3**, the shell guard reading the embedded table: `internal/shellguard` would import `internal/langtable`, outside the closed import set PATTERN-leaf-packages gives it. Mechanism blocked (F-W1).
- **D3**, `lym loom fmt a.cs`: the dotnet row's formatter kind is `none`, so it refuses and names the language. `README.md` matches no row, so it refuses and names the extension. Purpose met.
- **D3**, the extra row of the acceptance test, through gate scope, red-first and the farm route: these sit behind `gateslot.Config`, which is loaded from config, so the table can be handed in. The plan-check leg is F-W2. Gate legs met.
- **D5**, `computeOverlap` with task `internal/x/a.go` and parent `internal/x/b.go`: the go-packages rows give `.go`, so `internal/x` is overlap. Its callers in `finalize.go:1700` and `parentalign.go:490` sit in `landingshed`, which imports `configengine`. Purpose met.
- **D5**, a citation of `internal/x/a.cs#Foo` in a dotnet hub: the rows with a glyph alphabet are go and dotnet, so `.go` and `.cs` are accepted as today. Purpose met.
- **D5**, the fixer test files when the plan does not parse: this reads as none, the none row has no patterns, so every path counts as a test file, as today. Purpose met.
- **D6**, the scan on the tree this task leaves: whole literals remain in Go files that implement no kind D3 declares and get no D5 reading. Purpose ("passes on the tree") not met (F-W5).
- **D7**, a hub whose `gate.scoper` is `none`: the none row names go's farm block, so the wire language is `go` and the farm server runs it. A python hub has no farm block, so its runs stay local with today's reason. Purpose met.
- **D9** with the added entry: not a mechanism, so not walked.

**Findings**

- **F-W1** — BLOCKING, design, `_lym/discussion/decision-record.md#D3`
  - Summary: D3 has the shell guard read the embedded table "through the one load of it in `internal/langtable`". That makes `internal/shellguard` import `internal/langtable`, but PATTERN-leaf-packages limits `internal/shellguard` to the standard library, `internal/agentname` and `internal/gateslot`. The record declares no change to that entry and does not route the read through `gateslot`.
  - Evidence: `pattern/PATTERN-leaf-packages.md:70-76`; `go list` imports of `internal/shellguard` are `fmt`, `agentname`, `gateslot`, `maps`, `slices`, `strings`; decision-record.md:93.
- **F-W2** — MEDIUM, design, `_lym/discussion/decision-record.md#D3`
  - Summary: D3's last paragraph covers only consumers that load a hub's config, plus the farm server and the shell guard. The plan checks are neither: `internal/planparser` loads no config. D5 still has them read "the plan's row", and D3's extra-row acceptance test hands a table to the "plan language checks". The record never says how planparser receives the table, so the test either needs a test-only seam or the production path reads a package-level table, which D3 forbids.
  - Evidence: `go list` imports of `internal/planparser` include no `configengine` or `gateslot`; `internal/planparser/validate.go:132-146`; decision-record.md:92-93, 109, 211.
- **F-W3** — LOW, consistency, `_lym/discussion/decision-record.md#D5`
  - Summary: D5 lists the shell guard's fixed language-neutral entries as `md`, `yaml`, `toml`, `sh` and `ps1`. The site's `ya?ml` also refuses `.yml`, so rebuilding the pattern from the record narrows the guard. That breaks D1's bound and D5's no-change claim.
  - Evidence: `internal/shellguard/rows.go:311`; decision-record.md:124.
- **F-W4** — LOW, consistency, `_lym/discussion/decision-record.md#D5`
  - Summary: The fixer cap also refuses the `Directory.Build.` prefix, which is .NET-specific, and any path with a `.github` segment. D5 names only `Makefile` and `gate.yaml` as fixed entries, and the dotnet row's list lacks the prefix. Neither landing is stated, so a move done as written drops the refusal of files such as `Directory.Build.rsp`.
  - Evidence: `internal/landingshed/fixcap.go` `isBuildConfigPath` (the `.github` segment check and `strings.HasPrefix(base, "Directory.Build.")`); decision-record.md:59, 124.
- **F-W5** — MEDIUM, design, `_lym/discussion/decision-record.md#D6`
  - Summary: D6's exempt rule is "each file that holds a D3 registry entry or implements a kind", and every other site "reads its literals from the row, so the scan passes". Yet whole `".go"` or `"go.mod"` literals sit in files that implement no kind D3 declares and that D5 gives no reading. These include:
    - `gatecli/budget.go` (`owningPackageDir`, `holdsGoFile`; the package time budget is not among the gate extras kind's listed parts);
    - `gatecli/gomodule.go` and `gatecli/tierrun.go` `modulePathOf`;
    - `gatecli/cardtiers.go`;
    - `planparser/targetdirs.go:147,407`, `verifypackage.go:162`, `nestedmodules.go:16`, `exportname.go:31` and `validate.go:182,690`;
    - `planglyph`'s `buildenv.go`, `callercoverage.go`, `deleteorder.go` and `typesload.go`.

    Run as written, the scan fails on the tree the task leaves unless the plan writer decides on its own which kind each file belongs to. The fix assigns these Go-module behaviours to the gate extras `go` kind and the plan kind `go`, or lists them as exempt Go tooling.
  - Evidence: the tree-wide literal grep and the file headers in the manifest; decision-record.md:81, 86, 133-135.

**Tool calls**
1. `go list` imports of planparser, planglyph, loomshed, landingshed, buildcache and batcher, plus the callers of `computeOverlap`: to see which D5 sites load hub config. The manifest lacked these imports and callers.
2. A grep of the `farmwire.Language` type and of `farmserve/language.go`'s lookup: to walk D7's farm language path. The manifest lacked the farm language type.

I created no throwaway repository.
