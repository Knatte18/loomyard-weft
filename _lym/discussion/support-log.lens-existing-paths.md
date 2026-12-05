```yaml
lens: existing-paths
outcome: reported
```

Lens existing-paths: I traced the code paths that read or write what each decision changes and checked whether each decision's result survives them.

## Findings

**BLOCKING, D2/D5/D7: the `none` row cannot keep its farm behaviour.**
- Today the scoper table's `none` row has `FarmLanguage: farmwire.LanguageGo`, so a `none` hub sends its tiers to the farm as Go (`internal/gateslot/scoper.go`).
- Under D2 a row's farm facts are its own farm block. D5 says `farmwire.Languages` lists the rows that carry a farm block, and D7 says the farm runs exactly those rows.
- A `none` row with a farm block would therefore add a farm language `none`. That brings a toolchain dir named `none` through `lymdirs.FarmToolchainDirName`, `none` entries in the hello's toolchains, and a hub-side language map key.
- A `none` row without a farm block keeps a `none` hub's tiers local. That breaks D5's promise that nothing changes for `none`.
- The record needs a row to be able to name another row's farm block, such as "farm: go", separate from the farm language set.

**MEDIUM, D1: two spellings for one plan language break `lym loom join-parts`.**
- `internal/planparser/join.go` refuses parts whose raw `Plan.Language` strings differ, then writes `plans[0].Language` back out.
- Under D1, one part written `csharp` and another `dotnet` name the same row but are refused.
- `loomcli/landingdeps.go` passes `PlanLanguage(plan)` as a raw string into `IsTestFile`. A spelling that misses the lookup answers "test file" for every path.
- D1 should say the parser stores one canonical row name, or that every reader resolves the row before comparing.

**MEDIUM, D5: the shell guard's source pattern would lose non-language extensions.**
- `sourceFilePattern` in `internal/shellguard/rows.go` also covers md, yaml, toml, sh and ps1. These belong to no row, and the guard refuses heredocs and redirects into them.
- D5 says the pattern "is built from every row's source extensions and build-config names". Read as written, it drops those extensions and weakens a guard.
- The record should say the language-neutral extensions stay fixed in the guard and only the language part comes from the rows. It should also state the bound.

**MEDIUM, D2/D3/D5: commentlint is built on Go's lexer, so a comment-marker field does nothing.**
- `internal/commentlint/lint.go` tokenizes with `go/token` and only considers `//` COMMENT tokens.
- `internal/commentlint/diff.go` only considers files ending in `.go`.
- A row's line-comment marker, such as `#` for python, cannot drive a Go lexer. If commentlint did lint python, that would change python's behaviour, which D5 rules out.
- Either make commentlint a kind (`go` or `none`) or leave it as an exempt Go adapter. Drop the marker field.

**MEDIUM, D6: the scan's row-name literals collide with unrelated code.**
- `"none"` appears as a string literal in 70 non-test files.
- `"go"` is also `shedrun.DriverGo`, the go-driver of a run, and the `exec.Command("go", ...)` in `internal/hardencli/cli.go`. Neither is about a hub's language.
- A scan for row names as literals either fails on the tree this task leaves or needs an exempt set covering most of the tree, which empties D6's acceptance criterion.
- Limit the scan to extension and build-config literals plus language comparisons, or to row names in comparison position.

**LOW, D1: the plan specs tell plan writers the old language list.**
- `contracts/specs/loom-plan-spec.md`, `contracts/specs/loom-plan-csharp-spec.md` and `contracts/stencils/loom/loom-block-plan-overview.md` name the plan `language` values as `go`/`csharp`/`none`.
- The `plan-language-unrecognized` message in `internal/planparser/validate.go` lists the same three values.
- D1 widens the set, but no Scope item or `Review:` criterion updates these texts.

## Paths traced

**D1 (`gate.scoper` names, plan language)**
- `gateslot/config.go` load validation and `scoperNameList` read names in table order: survives.
- The `--guards` refusals in `gatecli/tiers.go` name the go scoper: survive.
- `gatecli/scope.go:240` prints the scoper name: survives.
- `planparser/parse.go` and `validate.go` language checks: these are D5 sites, and survive if they are moved.
- `planparser/join.go` equality check: breaks.
- `loomcli/landingdeps.go` into `IsTestFile`: at risk.
- `plankit`, the test-only plan writer, writes the language back out: survives.

**D3/D5 (build cache and Go extras)**
- `beamcli/dobbyprime.go` reads `GoExtras` and calls `buildcache.Trim(cfg.Scoper)`: survives if it reads the kinds.
- The `buildcache` `trims` map, keyed by `BuildCache`: survives.
- The `buildcache` Report's `scoper` JSON field is output only: survives.

**D5 (shell guard)**
- The heredoc, tee and redirect rows that use `sourceFilePattern`: break as worded.

**D5 (commentlint)**
- The `.go` filter in `diff.go` and the Go lexer in `lint.go`: the marker field is misread.

**D5/D7 (farm)**
- The `none` row's farm language: breaks.
- The language names persisted in the farmlisten state record and in hub `gate.farm.toolchains` values: unchanged, survive.

**D6 (scan)**
- String literals `"none"` and `"go"` across the tree: collide.

**D7 (farm update)**
- `farmlisten/update.go` sends the hub's build before any run: survives, and supports D7's claim.

## Tool calls made
1. Grepped for plan-language string comparisons. My context did not hold where `Plan.Language` is compared outside `reviewclass.go`.
2. Grepped for readers of `IsTestFile`, `PlanLanguage` and `.Language`, and for specs naming the language values. My context did not hold `join.go`, `landingdeps.go` or the spec mentions.
3. Read the shell guard's `sourceFilePattern` and counted `"none"` and `"go"` literals. My context held only the subagent's summary of the pattern and no literal counts.
4. Checked commentlint's file selection, the uses of `"go"` in the seed and harden files, readers of the scoper name, and buildcache's keys. My context lacked commentlint's lexer basis and the scoper readers outside `gateslot`.
