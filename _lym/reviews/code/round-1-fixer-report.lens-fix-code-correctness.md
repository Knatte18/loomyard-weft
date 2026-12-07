```yaml
lens: fix-code-correctness
outcome: reported
```

Task: the fix-code-correctness check of the F1, F2 and F3 change set.

**LOW**: `alphabetReferences`, the new `case *ast.Ident` branch in `internal/planglyph/alphabetscan_enforcement_test.go`.

- **Summary:** under a dot import, an identifier that declares or keys something named `CSharp` or `Python` is reported as a reference to the glyph constant.
- **Evidence:** take `import . "github.com/Knatte18/quarry/glyph"` with `type t struct{ CSharp int }` and `var _ = t{CSharp: 1}`. Neither `CSharp` is a `SelectorExpr.Sel`, so `!selected[node]` holds and both are recorded, though neither names the constant. This contradicts the doc's "every place in file that names a scanned alphabet constant".
- **Effect:** it can only fail the scan loudly, never let a real reference through, and it needs a dot import of the glyph package. The full `./internal/planglyph` run passed, so no current file triggers it.

No other findings:

- **Other inputs traced:**
  - Two aliases both match.
  - A dot import plus a named import records `a.CSharp` once, because its `Sel` is marked before the identifier is visited.
  - `CSharp.String()` under a dot import is recorded through `X`.
  - A blank import matches nothing.
  - An `Unquote` error skips that import.
- **Callers:** the signature is unchanged, and both callers (the `Detector` subtest and the repository walk) still hold.
- **New rows:** `ADotImport` and `TwoNamesForOneImport` both failed against the old code in the gate run. `ADotImport` would also fail without the `selected` exclusion, since `other.Python` would then be reported (by reading, not run).
- **F2 and F3:** these change only a comment and the blast radius line, and `lym loom validate-description` answered ok.

I made no further tool calls and created no throwaway repositories.
