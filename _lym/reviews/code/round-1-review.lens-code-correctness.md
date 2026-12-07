```yaml
lens: code-correctness
outcome: reported
```

Task: review the diff's changed functions and branches for correctness (code-correctness lens).

**Functions and branches checked**

- `applyEdits`, `glyphchain_helper_test.go:51-72`:
  - nil edits: the function does nothing. Correct.
  - Empty `old`: the new text is appended. Correct.
  - `old` occurring 0 or 2 times: `Fatalf` names the count. Correct.
  - `ReadFile` or `WriteFile` fails: `Fatalf` names the path. Correct.
  - Behaviour matches the loop it replaces in `commitEdits`. Correct.
- `commitEdits`, `glyphchain_integration_test.go:45-49`: it delegates to `applyEdits(f.t, f.root, edits)` and then runs git add, commit and rev-parse as before. Correct.
- `copyPythonChainFixture`: copies the package-relative `testdata/pythonchain` into a `t.TempDir()`, and a `CopyFS` error is fatal. Correct.
- Gates loop, `gap != ""` branch: it only logs. Correct.
- Gates loop, `files` nil: `writeFixtureFiles` loops over nothing. Correct.
- Gates loop, `build` and `doneChecks` both nil: returns before `DoneChecks`, so a row with no `build` or `doneChecks` never runs `DoneChecks`, as the field comment states. Correct.
- Gates loop, `build` nil with `doneChecks` set (the not-yet-built Create, rename-not-done and delete-not-done rows): `applyEdits(nil)` does nothing, `ParsePlan` reads the canonicalized plan, and `DoneChecks` runs. Correct.
- Gates loop, `doneChecks` nil with `build` set: want becomes `[]findingKey{}`, `sortedKeys` returns an empty non-nil slice, and `slices.Equal` compares them. Correct.
- Gates loop, the duplicated `rename-not-done` keys: `sortedKeys` keeps duplicates and `slices.Equal` compares them by position. Correct.
- Gates loop, `ParsePlan` or `DoneChecks` error: `Fatalf`. Correct.
- Gates loop, `canonical` set: this is a `strings.Contains` on card 1. It cannot fail on the rows whose draft already equals the canonical handle. **Finding 1.**
- Build edits against `circle.py` as the diff shows it:
  - `"    class Style:"`, `"def area(radius):"`, `"def scale(self, by):"` and `"\n    class Style:\n        pass\n"` each occur once.
  - The appended `perimeter` text lands at module level after the nested class.
  - Correct.
- Drift loop:
  - The `build` edit runs before the plan is written and before `DetectDrift`.
  - `findings` nil becomes an empty want.
  - The `rewritten` check looks for the backticked new glyph. Card 1 held `scale` before, so this check is not vacuous.
  - Correct.
- Scope-guard loop:
  - Every finding is checked to be an informational `scope-outside-plan`.
  - Both `got` and `want` are nil when nothing is reported, and `slices.Equal(nil, nil)` is true.
  - The gap row: under python, `RefScope("shapes.circle#")` gives unit `shapes.circle`, which has a file extension. It reads as file `shapes.circle`, not `src/shapes/circle.py`, so the guard reports the method, which matches the pinned row (`targetdirs.go:184-185`, `scope.go:157-182`).
  - The handle row: `resolveKeyFor` strips `plan:`, so the union matches the created ID (`scope.go:25-33`).
  - Correct.

**Findings**

1. MEDIUM, design. `internal/planglyph/glyphchain_python_test.go:259-263`, with the rows at lines 169-172, 196-200, 203-206 and 221-225.
   - In four rows, the draft handle in the card is already the string the canonical check looks for:
     - the not-yet-built Create `plan:shapes.circle#perimeter`;
     - both module-function rename rows, `plan:shapes.circle#surface`;
     - the class rename `plan:shapes.circle#Ring`.
   - The check passes whether or not the plan gate canonicalized or rewrote the card, so "renames to the canonical handle" is never tested.
   - The Go rename leg avoids this by drafting in a wrong unit (`glyphchain_helper_test.go:107-115`, `newRenameLeg`).
   - The check is also a substring match, so a canonical such as `…#perimeter` would match a rewrite to `…#perimeterX`.
   - Evidence: the rows at lines 169-172, 196-200, 203-206 and 221-225 of the diff piece `001-internal-planglyph.diff` (lines 247-302 of that file), and the check at piece lines 337-341.

No other branch I ran gives a wrong result, swallows an error or leaves state inconsistent.

I made no tool calls and created no throwaway repositories.
