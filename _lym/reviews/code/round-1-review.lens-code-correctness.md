```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes, with concrete inputs.

**Per function or branch: the case I ran, and whether it is correct**

- `otherAlphabetsHint`, go plan, entry `Glyphchain.Sharp#Renderer.Draw(int)`:
  - the go row is own and skipped; the none row has no alphabet and is skipped;
  - the dotnet row's `csharp` alphabet parses it, so `` `language: csharp` `` is added;
  - python rejects it (parens).
  - Detail is `; it parses as a glyph under `language: csharp`, so set the plan's language to match`. Correct.
- `otherAlphabetsHint`, csharp plan, entry `internal/foo#Bar.Baz`: C# rejects the slashed unit and Go accepts it (two components, no parens), so the hint names `` `language: go` ``. Correct per D5. The value is the alphabet name, which `PlanRow` resolves.
- `otherAlphabetsHint`, csharp plan, entry `a/b#Draw(int)`: Go rejects the parens (`checkGoMember` `ReasonMemberParens`) and Python rejects it too, so it returns "". Correct.
- `otherAlphabetsHint`, a table whose alphabet quarry does not know: `glyph.Parse` returns `ReasonUnsupportedLanguage` and the row is skipped. Correct.
  - The `slices.Contains` dedup is unreachable, because `checkGlyphAlphabets` (langtable.go:748) refuses two rows sharing an alphabet. Harmless.
- `checkGlyphMalformed`, `none` or unrecognized language: `planLanguage` is not ok, so it returns early as before. Correct.
- `checkRenameNamespacePair`: `kind()` gives none for an unrecognized language, so the check is off, as the former `planLanguage` gate was.
  - Absent language and `go` read as the go kind: off.
  - `dotnet` and `csharp` read as the csharp kind: on. The detail prints the plan's own value, e.g. `language: dotnet`. Correct.
- `Plan.ParseMintedID`, csharp kind: `glyph.Parse(CSharp, id)`. Go, python or none kind: an error naming the language and id. An empty `p.Language` prints `""`. Correct.
- `TargetHolds`, go plan, member `Ns.Sub#T.M(int)`: `ParseRef` fails on the parens, then `ParseMintedID` errors, and `err != nil` returns false.
  - Before, the member was parsed as C# and its unit compared. The change is intended by D5. The error flows into the next condition correctly.
- `TargetHolds`, csharp plan, member C# rejects: `ParseRef` already ran `glyph.Parse(CSharp)` first, so the fallback repeats the same parse and fails the same way, returning false.
  - Correct, but the fallback can never change the result under the shipped table.
- `TargetHolds`, nil plan: it defaults to `&amp;Plan{}`, the go kind, and the fallback errors. Correct.
- `csharpResignAccepted` / `csharpResignWay`, csharp-kind plan with a minted id: they parse as before. Correct for the shipped table.
  - A row whose alphabet is `csharp` but whose kind is not csharp fails, finding 1.
- `resignTargets`, a plan whose kind re-signs no member: nil. Correct.
- `resignTargets`, csharp plan, an Edit arrow with target `plan:Ns#T.M` or a malformed glyph:
  - before, the filter dropped it; now it is a re-sign target, and only a later card naming the same exact string gets a boundary;
  - both shapes are refused at the plan gate (`gateResignTarget` handle → finding, validate.go:736; glyph-malformed via `card.Targets`, parse.go:669). Correct for validated plans.
- `alphabetReferences`:
  - `glyph.CSharp`, `q.Python`, `glyph.Go`, and another package named glyph: correct.
  - A dot import of the glyph package does not match, finding 2.
  - Two imports of the glyph path under different names: only the last name is kept, so references through the first are missed (finding 2).
- `EveryRowAlphabetButGoIsScanned`: the shipped rows give alphabets go (skipped), csharp and python, both scanned. Correct.
- Lenses `typescript` layer: its lens names `error-handling`, `test-gaps`, `performance`, `api-design` and `concurrency` all exist in the base (template.yaml:60-92). It loads through the per-layer subtest. Correct.

**Findings**

1. LOW, design, `internal/planglyph/resign.go:94-98` (and `:134`)
   - Summary: the C# re-sign check, keyed by the alphabet in `alphabetCodes`, now parses the minted id through the plan's kind. Under a row whose `glyph_alphabet` is `csharp` but whose kind is not csharp, `ParseMintedID` errors and the error is swallowed. Every C# re-sign head is then refused as `resign-head-mismatch`, with the misleading way forward "use a Rename pair for a name change…".
   - Nothing ties a row's alphabet to its plan kind: `parsePlan` reads an absent kind as none (langtable.go:727), and `checkGlyphAlphabets` (langtable.go:748) checks only uniqueness. Before the diff, the parse depended on the alphabet alone.
   - Evidence: resign.go:94-98, plankind.go:55-60, langtable.go:727-760.
   - Only a change to the shipped table can reach this, since no hub overrides a row.
2. LOW, design, `internal/planglyph/alphabetscan_enforcement_test.go:279-306`
   - Summary: `alphabetReferences` misses a dot import of quarry's glyph package. The local name becomes `.`, and an unqualified `CSharp` is no `SelectorExpr`, so it is never matched.
   - When a file imports the glyph path twice under two names, only the last name is matched.
   - The change description says the scan works "under any import name", which these cases contradict.
   - Evidence: alphabetscan_enforcement_test.go:281-289 and :299.
3. NIT, design, `internal/planparser/targetdirs.go:299-302`
   - Summary: under the only kind that supplies a parse (csharp), `ParseRef` has already run `glyph.Parse(CSharp, member)`, so the `ParseMintedID` fallback re-runs the identical parse and can never change `TargetHolds`'s result under the shipped table.
   - This is the shape D5 asks for, so it is noted only as a no-op.
   - Evidence: glyphref.go:21-33, plankind.go:48-49.

**Tool calls**

- Read quarry `checkGoMember` and the C#/Python parse entry points: the manifest held only `parseGo`/`checkGoUnit`, and I needed whether Go rejects parens and deep members to trace the hint cases.
- Grepped `langtable.go` for alphabet/kind validation: the manifest lacked whether a row's alphabet is tied to its plan kind, which finding 1 turns on.

No throwaway repositories created.
