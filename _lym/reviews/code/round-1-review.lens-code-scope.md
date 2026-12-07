```yaml
lens: code-scope
outcome: reported
```

**Lens: code-scope.** I traced each change in the diff to the decision that asks for it, and checked each decision for the changes that build it.

**Per change:**
- **C1. Python fixture** (`internal/planglyph/testdata/pythonchain/`: `src/shapes/__init__.py`, `circle.py`, `geo/__init__.py`, `geo/square.py`, `tests/test_circle.py`): traces to Goal point 1 ("a small Python fixture under `internal/planglyph/testdata`").
- **C2. `TestGlyphChain_Python` and `copyPythonChainFixture`** (`internal/planglyph/glyphchain_python_test.go`): traces to Goal points 1 and 2 (one broad test built like `TestGlyphChain_CSharp`). Its gap rows trace to the Added-after-Discussion entry ("leave faults [a]-[f] pinned as known gaps").
- **C3. `applyEdits` moved out of `commitEdits`** (`glyphchain_helper_test.go:48-72`, `glyphchain_integration_test.go:45-49`): forced by C2. The untagged test edits a fixture copy that has no commit, and the commit message says so.

**Per decision:**
- **Goal 1** (one broad Python chain test covering module and member glyphs, file glyphs, a handle and a rename): built by C1 and C2. Module, member, file and file-self glyphs, Create handles and renames all have rows.
- **Goal 2** (one broad test, never one per corner): built by C2, which is one test function with three tables.
- **Goal 3** (wait for the `pyt` trial and fold its faults into the test): replaced by the Added-after-Discussion entry ("nothing to fold in: hand off without trial cases"). The diff adds no trial cases, which matches.
- **Added after Discussion** (pin [a]–[f] as known gaps, fix none, file four board notes):
  - Built by C2's gap rows: [a] is the method Create row, [b] the method rename row, [c] the method re-sign row, [d] the rejected handle body row, and [e] the dotted module self glyph row in the scope guard table.
  - The diff changes no production code, so "fix none" holds.
  - Notes B2–B5 exist on the board. They live outside the diff.
  - Nothing pins [f]; see the finding below.

**Findings**

1. **MEDIUM · class `scope`** · `internal/planglyph/glyphchain_python_test.go`, the "scope guard" table (diff piece 001, lines 341–364).
   - **Summary:** gap [f] has no pinned row. The record asks for "faults [a]-[f] pinned as known gaps in TestGlyphChain_Python" and groups "[e]+[f] ScopeGuard/RefScope reading dotted module self glyphs as paths". The scope guard table pins only the dotted case (`shapes.circle#` → `circleFile`).
   - **Which fault [f] is:** this is inferred, because the record never defines it. Note B5's Cause names a second case beside the dotted module: "a one-segment module such as `circle#` reads as a directory". `RefScope` turns `shapes#` into the directory `shapes`, not `src/shapes`.
   - **Gap:** no row targets a one-segment module or package self glyph. If the fix for that case lands, no row will change.
   - **Fix:** add a scope-guard row targeting `shapes#`, the package that directly holds `src/shapes/circle.py`. Pin today's finding `[]string{circleFile}` and add a gap note naming the one-segment module scope.
   - **Evidence:** `_lym/discussion/decision-record.md:26`; B5 body, `## Cause` (from `lym board get B5 --body`); `internal/planparser/targetdirs.go:176-191`.

No other scope finding: no change in the diff lacks a decision.

Tool calls: none. Throwaway repositories created: none.
