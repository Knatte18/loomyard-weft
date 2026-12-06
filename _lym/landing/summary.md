# Read Go-only checks through the language row, not on every hub

Four code paths that read Go source ran on python and dotnet hubs without the go kind chosen.
Each now reads its language through the plan's or the hub's language row, or sits behind the go kind.
A non-Go hub with a gate config no longer has a `.go` literal reach it through these paths.
A hub with no gate config still judges parts exports under the plan format's absent language, `go`.

## What changes

- **Parts check.**
  `planparser.CheckExportName` took no language and judged every `plan:` export under an empty plan, which names the absent plan language `go`.
  It now takes the plan language, and `partsparser.Check` and `partsparser.Validate` pass it on.
  `handle-malformed` refuses a Go file as an export's unit only under a plan language of the go plan kind.
  `NewPartsGate`, `lym loom validate-parts` and `shedrecipe.Env` carry the hub's language row name (`HubLanguage`, read from `gate.yaml` in `loomcli` wiring).
  A hub with no gate config keeps the absent language.
- **Card target directories.**
  `unitDir` set `NamesGo` from a `.go` extension under every plan language.
  `targetDir` now sets it only for a plan whose row has the go plan kind, so `CardTargetDirs` and its callers in `batcher` get `NamesGo` false elsewhere.
- **Ambiguity classification.**
  `classifyAmbiguity` read `.go` candidate files for build constraints ahead of any plan-kind check.
  It now takes a `goSource` flag and, without it, reads no file and describes every candidate as carrying no constraint.
  The plan-based callers (`create.go`, `handle.go`, `donecheck.go`, `resolve.go`, `plangate.go`, `deleteorder.go`) pass `plan.GoToolchain()`.
  `index.go`'s glyph resolver has no plan, so it sets the flag when every candidate's glyph alphabet names a go-kind row, through the new `planparser.GoToolchainAlphabet`.
- **Tier test reading in `gatecli`.**
  `impactset.HoldsTierTest` and `impactset.TestsUseLymBinary` read `_test.go` files whenever a tier command held `{test_targets}` or set `PrebuiltLym`.
  A new `readsTierTests` field on the scope kind is true only for go-packages.
  Under any other scope kind, `{test_targets}` renders every target, and a tier asking for a prebuilt `lym` always builds it.
  `needsPrebuiltLym` now takes the test request to read that flag.

`contracts/specs/loom-parts-spec.md` states the new `handle-malformed` rule.

## Design decisions

- `CheckExportName`, `partsparser.Check`, `partsparser.Validate`, `NewPartsGate`, `classifyAmbiguity`, `partitionedAnswers` and `resolveVerdict` gain a parameter.
  Every caller in the tree is updated.
  An empty language argument, and an empty `HubLanguage`, keep falling back to the plan format's absent language.
- A non-Go scope kind skips narrowing instead of reading another language's test files.
  The cost is that a tier on such a hub may run packages that narrowing would have dropped.
- A glyph answer has no plan, so its language comes from the candidates' own alphabets.

## To check by hand

- The hub language reaches the parts check from `gate.yaml` through `loomcli` wiring, `shedrecipe.Env`, `NewPartsGate` and `partsparser.Validate`.
  The tests pin this path in pieces, so confirm the chain from `wire` to the parts check is covered end to end.
- Run a parts check on a non-Go hub whose parts export a handle with a `.go` unit.
  It should no longer raise `handle-malformed`.

## Merge danger

**Door:** two-way
**Blast radius:** gate
