---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/planglyph/scope.go:95
    summary: A renamed symbol whose old side a Python self glyph holds and whose new side only a file scope covers (or the reverse) is still reported as scope-outside-plan, because the report closure requires one method to cover both sides.
    fix: "In ScopeGuard's renamed loop at scope.go:95, skip the pair when each side is covered on its own, judging a side covered when symbolFilesCovered(plan, cards, []string{side.File}) or selfGlyphsHold(plan, cards, []string{side.ID}) holds, for side in rp.From and rp.To; only otherwise call report. Reword the contract line at scope.go:48 to: A renamed symbol is covered when each of its old and new sides is, by its file or by its glyph's unit. Add a row to the scope guard table in TestGlyphChain_Python only if the fixer judges it worth one; the tests lens found no test required."
---

### [LOW] A rename covered on each side by a different kind of target is still reported

**Location:** `internal/planglyph/scope.go:95`, with the `report` closure at `scope.go:69`.

**Issue:** `report` covers a symbol when `symbolFilesCovered` covers every file or `selfGlyphsHold` holds every id.
For a rename, the two checks each take both sides at once.
Take a cross-module rename from `shapes.circle#Circle.x` in `src/shapes/circle.py` to `shapes.square#Square.x` in `src/shapes/square.py`, with the cards targeting `shapes.circle#` and `src/shapes/square.py`.
No path scope covers `circle.py`, and no self glyph holds `shapes.square`, so the pair is reported although the cards cover each side.
The finding is informational, so the cost is a false deviation in the batch record, never a failed fork.
The contract line at `scope.go:48` states the both-glyphs rule but not that mixed coverage fails.

## Rejected

- Nil plan reaching `selfGlyphsHold` panics on `plan.GlyphLanguage()`: no caller passes a nil plan (`runplan/postbatch.go` passes a loaded one), so this is the trust-the-caller case.
- One dotted unit under two source roots, such as `src/shapes/circle.py` and `lib/shapes/circle.py`, is held by one self glyph: the target names the unit, and quarry mints the same unit for both, so this follows the glyph's meaning.
- A symbol-less edit to a module's own file stays reported under a module self glyph: the board entry let the change treat the unit as covering no path, and the `ScopeGuard` contract states this choice.
- `planparser.RefScope` and `RefFile` left unchanged: quarry's `Glyph.UnitPath` returns false for every Python glyph, so neither reads a Python unit as a path; the change description says so correctly, and no consumer of the two shares the cause the entry named.
- The `Loosened-Check:` trailer on the status-read allowlist row: the tripwire matches the `Unit` selector by name alone, and `pythonModuleHolds` reads `glyph.Glyph.Unit`, no resolve status, worded like the existing `repo.go:siblingMembers` row.
- Merge danger `two-way` with blast radius `planglyph`: the diff changes only which informational scope findings `ScopeGuard` returns, with no record format, config meaning, data deletion or outward push.
