```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. I listed each critical behaviour the diff adds or fixes with the test that pins it, and checked the added tests for vacuity and redundancy.

**Per critical behaviour, the test that pins it**
- Production behaviour added or fixed: none. The diff changes only test files and fixtures, and it fixes no production defect (the decision record pins the Python gaps and fixes none). No critical behaviour goes uncovered.
- `applyEdits`, moved out of `commitEdits` (test support, `glyphchain_helper_test.go:48-72`): pinned by its callers. `TestGlyphChain_Delta` and the other integration tests reach it through `commitEdits` (`glyphchain_integration_test.go:45-52`), and `TestGlyphChain_Python` calls it directly (`glyphchain_python_test.go:267`, `:319`). The "exactly once" `t.Fatalf` guard is unchanged, so behaviour is preserved.
- Redundancy: no other test in `internal/planglyph` holds a Python row. A case-insensitive grep for `python` outside the new file found none, including `drift_test.go` and `scope_test.go`. `TestGlyphChain_Python` is one broad table-driven test with three subtables, which fits the economy rules, so no narrow-test finding.

**Findings**

1. LOW, design. `internal/planglyph/glyphchain_python_test.go:196-225` (rows "a module function renames to the canonical handle…", "a module function rename not yet made…", "a class renames to the canonical handle").
   - The `canonical` check passes whether or not the plan gate canonicalizes the handle. Each rename row's draft to-side already is the expected canonical text (`plan:shapes.circle#surface`, `plan:shapes.circle#Ring`), so a `strings.Contains` on card 1 holds even if nothing rewrote the card. So "renames to the canonical handle" is not checked.
   - The same holds for "a Create handle of a module function not yet built is create-not-done" (`:168-172`), whose draft is `plan:shapes.circle#perimeter`, equal to its `canonical`.
   - Compare the Go rename leg, which drafts in a wrong unit through `newRenameLeg(glyph, "dirname")` (`glyphchain_helper_test.go:107-115`, `:294-297`) so that the rewrite is observable.
   - Fix: give each rename row a draft that differs from the canonical handle, the way the Go and C# rename rows do. For example, `plan:shapes.circle#Circle.Paint` → `plan:shapes.circle#Paint`, or a wrong-module draft if the Python canonicalizer rewrites the unit. Or drop the `canonical` field on rows where it cannot differ.
   - Evidence: `glyphchain_python_test.go:197-199`, `:204-206`, `:222-224`, `:259-262`.

2. NIT, design. `internal/planglyph/glyphchain_python_test.go:260`.
   - The canonical check is a bare substring match, so `plan:shapes.circle#perimeter` would also pass on `plan:shapes.circle#perimeterX` or `…#perimeter(radius)`.
   - The drift subtable already anchors with backticks (`:333`).
   - Fix: match ``"`"+tt.canonical+"`"`` as the drift rows do.
   - Evidence: `glyphchain_python_test.go:260`, `:333`.

Outside my lens: the scope-guard table has no row for a one-segment module or package self glyph (`shapes#`). Board note B5 names that defect as part of [e]+[f], and a row for it would change when B5 is fixed. That belongs to the scope lens and the handler.

Tool calls: none. Everything came from inherited context. I created no throwaway repositories.
