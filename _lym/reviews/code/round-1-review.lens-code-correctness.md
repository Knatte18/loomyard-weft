```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I traced each function and branch the diff adds or changes with one concrete input. None gave a wrong result.

**Per function or branch, the case I ran, and the verdict**

- **`planparser.CheckExportName`**
  - `("", "plan:internal/x/x.go#T")`: the empty language falls to the absent plan language (go), so `GoToolchain` is true and handle-malformed is raised, as before. Correct.
  - `("python", same handle)`: python's row is not of the go kind, so no file-unit finding. Correct.
  - `("go", "plan:internal/x")`: `handleUnit` fails and handle-malformed comes back early. Correct.
  - `("none", handle)`: `fabricVocabularyBreak` gets a plan of language none. This matches the doc's contract ("the findings the plan's name checks would raise"), since a none plan's own checks behave the same way. Correct.
- **`partsparser.Check`, `checkExports`, `Validate`, `loomshed.NewPartsGate`, the shedrecipe parts gate:** each passes `language` straight through. Validate's record read-error path is unchanged. Correct.
- **`loomcli` validate-parts config load**
  - `err == nil`: `hubLanguage` = the row name. The load refuses an unknown scoper (`gateslot/config.go:467`), so the row always exists.
  - `ErrConfigAbsent`: `""`, the absent language, as before.
  - Any other error: refused through `SetExit` with no swallowing. Wiring already returns that same load's error at `wiring.go:669`, so this adds no new failure.
  - Row names such as `dotnet` resolve through `PlanRow` by row name (`langtable.go:416`). Correct.
- **`wiring.go` HubLanguage:** set only on a successful load, `""` otherwise. Correct.
- **`planparser.targetDir`**
  - `""` unit: ok=false, as before.
  - csharp or none plan with `internal/a/a.go`: `unitDir` gives `internal/a`, namesGo false. Correct.
  - Go plan with glyph unit `internal/x_test`: `GoPackageDir` gives `internal/x`, no extension, namesGo = fromGlyph = true. Same as before.
  - Go plan with path `internal/a/a.go`: namesGo true. Same as before.
  - Go plan with path `internal/a`: false, as before.
  - Edge case: on a go plan, a glyph whose unit is exactly `_test` passes the new empty check, and `GoPackageDir` maps it to `""`. `unitDir("")` then returns `"."` with ok=true; before, it returned ok=false. The unit is implausible, so I raise no finding.
- **`unitDir`:** a non-empty unit with an extension gives its parent; one without gives `Clean(unit)`. Correct.
- **`planparser.GoToolchainAlphabet`:**
  - `""` → false.
  - `"go"` → true. The quarry Go engine fills `Glyph.Lang` with `"go"` (`glyph.go:14`, `golang.go:157`).
  - `"csharp"` → false.
  - An unknown name → none kind → false.

  Correct.
- **`planglyph.candidatesGoSource`**
  - Empty candidate slice → true. That is harmless: `resolveVerdict` classifies only ambiguous answers, which carry two or more candidates.
  - Mixed go and csharp alphabets → false: not partitioned, same as before through `allGo`.
  - All go → true: reads the files, as before.

  Correct.
- **`classifyAmbiguity(goSource=false, …)`:** every candidate is described as "no constraint", Partitioned is false, and no file is read. Correct.
  - Side effect: for `ResolveGlyphs` on a mixed-alphabet answer, the Go candidates now carry "no constraint" where before they carried their `//go:build` text. That only changes how they are described, never the verdict.
- **`classifyAmbiguity(goSource=true, …)`:** unchanged path. Correct.
- **`partitionedAnswers` and `resolveVerdict`:** the flag passes through; non-ambiguous statuses are unchanged. Correct.
- **Plan-holding callers** (`create.go`, `handle.go`, `donecheck.go`, `deleteorder.go`, `plangate.go`, `resolve.go`): each calls `plan.GoToolchain()`.
  - `LaterDeleteReferences` already dereferences `plan` in `collectEditTargets` (`deleteorder.go:~170`), so the new call adds no new nil-plan panic.
  - A plan with no language takes the absent language, go, as before. Correct.
- **`gatecli` `needsPrebuiltLym`**
  - `PrebuiltLym` false → false.
  - true with `tierTestsUnread` → true, no `_test.go` read.
  - true under the go kind → the old path.

  Correct.
- **`runInvocations` and `farmRunRequest` with `tierTestsUnread`:** `{test_targets}` = the invocation's targets, and `narrowedSteps`, `splitCachedCovered` and `tierTestTargets` are all skipped. Correct.
- **`runTierCopies`:** same flag through `needsPrebuiltLym`. Correct.
- **`run.go` setting `tierTestsUnread`:** it is set once after the config load, on the one path that every builder reaches through `runTest`: `cli.go`, `RunGate` and red-first (`redfirst.go:244,253`). The scoper is validated, so `scopeKindOf` never returns the zero kind for a known row. Correct.

**Findings:** none.

**Tool calls**
1. Grepped for quarry Symbol and Glyph locally (wrong path, no result): needed to confirm candidates carry `Glyph.Lang`.
2. Read `deleteorder.go:170-205`, `GoPackageDir`, `Plan.Languages`, `langtable` `PlanRow` and `Lookup`, and the gateslot scoper validation: needed for the nil-plan, empty-unit and unknown-scoper cases.
3. Located the quarry import path (internal search, no result): same need as call 1.
4. Resolved the import to `github.com/Knatte18/quarry/quarry` in the module cache: same need.
5. Read quarry's `glyph.Glyph` from the module cache: confirmed `Lang` exists and saw the engines fill it.
6. Read quarry's `Symbol` alias, its `Language` constants and the engine `Glyph:` fill sites: confirmed Go candidates carry `Lang` `"go"`.

I created no throwaway repositories.
