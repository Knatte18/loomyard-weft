```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: I traced what the diff's changes force outside the lines it touches and found no findings.

**Per change, the set found and whether it is covered:**

- **`alphabetCode.selfGlyphHolds`, a new registry field, with entries for Go, C# and Python** (`internal/planglyph/alphabet.go`):
  - `TestAlphabetCodes_CoverEveryTableAlphabet` gains the `selfGlyphHolds` nil check. Covered.
  - PATTERN-language-table says `alphabetCodes` holds one entry per alphabet and a tier0 test fails on a gap. Every alphabet has an entry and the test checks it. Covered.
  - The `alphabet.go` file header gains a line naming the new concern. Covered.
  - The `planglyph/doc.go:22-23` line about per-alphabet code in `alphabetCodes` is generic and still true. Covered.
- **`pythonModuleHolds` reads `glyph.Glyph.Unit`**:
  - The tripwire in `internal/planglyph/status_enforcement_test.go` matches the `Unit` selector by name alone. The diff adds the allowlist row, worded like the existing `repo.go:siblingMembers` row.
  - The `Loosened-Check:` trailer on 598699066 names that row and its cause. Covered.
  - PATTERN-sole-parsers (`pattern/PATTERN-sole-parsers.md:62-71`) governs ref-shape classification. `pythonModuleHolds` splits a Unit that is already parsed, inside alphabet code that PATTERN-language-table puts behind `alphabetCodes`, so it classifies no ref shape. Not a violation.
- **`ScopeGuard` behaviour: a Python module or package self glyph now covers symbols, and the `report` closure takes a new `ids` argument** (`internal/planglyph/scope.go`):
  - The closure is local. All four call sites in `ScopeGuard` (renamed, created, deleted, modified) were updated.
  - Callers: `planglyph/index.go:152` `batchDelta.ScopeGuard`, the `planindex.go:151` interface and `runplan/postbatch.go:435`. They consume only `f.File` and the signature is unchanged. Covered.
  - Test fakes in `websterengine/gitfake_test.go:137` and `weaverengine/run_fixture_test.go:216` either delegate or stub, and run go-plan flows unaffected by a Python-only change. Covered.
  - `scope_test.go` (go and csharp rows) is unaffected, because Go and C# use `noUnitHold`. Covered.
  - `TestGlyphChain_Python` scope-guard rows: the known-gap rows and the `gap` field are removed, and a row for the subpackage self glyph `shapes.geo#` is added. Covered.
  - The `ScopeGuard` doc comment states the choice, including that a module self glyph covers no symbol-less file. Covered.
  - The `planglyph/doc.go:73` scope-outside-plan line is generic. Covered.
  - Specs and docs: `contracts/specs/loom-plan-checks-spec.md` and its `_bolt` copy mention package self glyphs only for other checks (lines 109, 162, 174, 270, 284), never scope-guard coverage. No stencil or spec states the Python scope-guard rule. Nothing left stale.
  - No other known-gap text refers to Python self glyphs. The remaining gap in `glyphchain_helper_test.go:183` is about Go struct fields. Covered.
- **`planparser.RefScope` and `RefFile`, unchanged:**
  - Consumers are `batcher/dag.go:182`, `batcher/estimate.go:331`, `loomshed/docgo.go:127,145,195,208`, `planparser/pythonseed.go:44`, `nestedmodules.go:84`, `csharpseed.go:47` and `RefCovers`.
  - All of them go through `refUnit`, which returns not-ok when `glyph.UnitPath` is false, and that is so for every Python glyph (quarry `glyph/unitpath.go:23-24`). The entry's stated cause, that they read a dotted unit as a path, therefore does not hold for them, and no consumer shares the defect. No change forced.
- **File length (PATTERN-file-length):** `scope.go` has 236 lines and `alphabet.go` 157, both far under 1000. Covered.
- **Commit messages and departures:**
  - bdcd586 carries a `Root-Cause:` trailer naming the defect the diff removes: `ScopeGuard` covered a symbol only through a path scope.
  - 598699066 carries the `Loosened-Check:` trailer above.
  - No `Pattern-Departure:` trailer is present, and none is needed.
- **Declared PATTERN changes:** the directive declares none, so there is nothing to land.

**Tool calls:**
1. Line counts of `scope.go` and `alphabet.go`, plus a grep of docs, specs and tests for stale known-gap or self-glyph wording. My context lacked the file lengths and any doc or spec stating the contract.
2. `glyphchain_test.go:20-45` and the `gap:` rows. To confirm the other known-gap mechanism holds no Python self-glyph row.
3. `pattern/PATTERN-sole-parsers.md` and `planglyph/doc.go` for glyph and unit rules. To judge whether `pythonModuleHolds`' Unit split breaks a repository rule.
4. `PATTERN-sole-parsers.md:55-90` and other `Unit` slicing in planglyph. To read the ref-shape chokepoint rule in full.
5. A grep of md, yaml and tmpl files for module or package self-glyph wording. To find any spec or stencil stating the scope-guard contract.
6. `contracts/specs/loom-plan-checks-spec.md` lines naming self glyphs. To confirm none states scope-guard coverage.

I created no throwaway repository.
