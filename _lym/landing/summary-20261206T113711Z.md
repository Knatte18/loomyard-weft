# Go-kind code runs only behind its kind on python and dotnet hubs

The literal scan exempts several files as the code of a go kind,
yet four of them ran on every hub whatever its language row chose.
Each now sits behind the kind it is exempt for, or reads its language through a row.

## Changes

- **Parts export names.** `planparser.CheckExportName` built an empty plan, whose absent language is `go`,
  so the parts check refused a `plan:` handle with a `.go` file unit on a python or dotnet hub too.
  It now takes the plan language the parts' plans name.
  `partsparser.Check` and `Validate`, `loomshed.NewPartsGate` and `lym loom validate-parts` pass the hub's language row name,
  carried to the parts gate as the new `shedrecipe.Env.HubLanguage`.
  A hub with no `gate.yaml` keeps the absent plan language, as before.
- **Card target directories.** `TargetDir.NamesGo` came from a `.go` extension under every plan language.
  `targetDir` now reads Go source only under the go plan kind; `unitDir` maps a spelling to its directory alone.
  `CardPackages`, the one reader of `NamesGo`, already runs only under the go-packages scope kind.
- **Build-constraint classification.** `classifyAmbiguity` read candidates' `.go` files ahead of any plan-kind check.
  It now takes a `goSource` flag and reads no file without it,
  describing every candidate as carrying no constraint and never partitioning the answer.
  Its plan-holding callers pass `plan.GoToolchain()`.
  `ResolveGlyphs` carries no plan, so it asks the new `planparser.GoToolchainAlphabet` of each candidate's glyph alphabet.
- **Tier test reads in the gate.** A tier command's `{test_targets}` narrowing and the prebuilt `lym` check read `_test.go` files
  whenever a tier held `{test_targets}` or set `prebuilt_lym`, a config choice open to any hub.
  The scope kind registry gains `readsTierTests`, set for go-packages alone, which `testRequest.tierTestsUnread` carries to the tier runs.
  Under any other kind `{test_targets}` renders every target, locally and on the farm,
  and a tier with `prebuilt_lym` always builds the binary, since it cannot tell whether a test uses it.

## Design decisions

- The parts check judges exports under the hub's language row name, which `PlanRow` resolves like a plan's own `language`.
  A part's plan on a dotnet hub names `csharp`, which resolves to the same row, so the export meets the checks its card will.
- A glyph answer with no plan decides Go source from its candidates' alphabets rather than from file extensions,
  so the Go reads stay behind the go plan kind with no extension literal outside the exempt files.
- `tierTestsUnread` is the negative of the kind's flag so that a `testRequest` built without a config keeps the go behaviour its callers rely on.
- The literal scan's exemption list is unchanged: each exempt file still holds only its kind's code, now reached only under that kind.

## Tests

- `TestCheckExportName` and `TestCheck` gain rows where a `.go` file unit passes under `python` and is refused under `go`.
- `TestCardTargetDirs` checks that a `.go` path names no Go under a `csharp` or `none` plan.
- `TestClassifyAmbiguity` checks that Go files under a plan of no go plan kind are not read.
- `TestPlanLanguage_NamesARowByItsNameOrItsGlyphAlphabet` covers `GoToolchainAlphabet`.
- `TestRunInvocationsTestTargets` checks that a kind reading no Go test files gives `{test_targets}` every target,
  and the prebuilt `lym` test checks that such a kind always builds.

## Merge danger

**Door:** two-way
**Blast radius:** gate
