```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the board entry's goal points, and each goal point to the changes that build it.

**Decisions** (the board entry's `## Goal` → `## Work`; the record has no `Added after Discussion` entries):
- **W1:** map a Python module unit to its file or package directory, or treat it as covering no path as a C# namespace does, and say which in the scope guard contract.
- **W2:** update the module self glyph known-gap row of `TestGlyphChain_Python`.

**Per change:**
- **C1** — `internal/planglyph/scope.go`: the new `selfGlyphsHold`, the `report` closure that now takes `ids`, and the ids each delta loop passes (renamed, created, deleted, modified). This traces to W1: a module or package self glyph now covers a symbol of its module or package, which fixes the case under "What was seen".
- **C2** — `internal/planglyph/alphabet.go`: the `selfGlyphHolds` field, `noUnitHold`, `pythonModuleHolds` and the file-header line. This traces to W1. Placing it per alphabet is forced by PATTERN-language-table (`alphabetCodes` has one entry per alphabet), so Go and C# get `noUnitHold`.
- **C3** — the `ScopeGuard` doc comment in `internal/planglyph/scope.go`. It adds the python self-glyph lines and "A Python module or package self glyph names no path, so it covers no such file". This traces to W1's "say which in the scope guard contract".
- **C4** — `internal/planglyph/alphabet_test.go`: the `selfGlyphHolds` missing-entry check. This is forced by C2: the PATTERN-language-table registry test must fail on a missing entry.
- **C5** — `internal/planglyph/glyphchain_python_test.go`:
  - The module and package rows flip to "covers it", and the `gap` field and its logging are removed. This traces to W2.
  - The entry names only the module row, but the package row carried the same gap and C1/C2 change its outcome, so its update is forced.
  - The new row "a subpackage of its package does not cover it" (`shapes.geo#`) is forced by C2. It pins the limit of the package hold that C2 introduces.
- **C6** — `internal/planglyph/status_enforcement_test.go`: the allowlist row for `alphabet.go:pythonModuleHolds`. This is forced by C2: the tripwire matches the `Unit` selector by name (`status_enforcement_test.go`, `statusVocabularySelectors`). The `Loosened-Check:` trailer on 598699066 covers it.

**Per decision:**
- **W1** is built by C1, C2 and C3. W1 offers two options, and the diff settles it per pass, both stated in the contract:
  - Symbols are covered by matching the unit with no path mapping. This is the module-or-package-directory option without a source root.
  - The file-level pass for symbol-less changes "covers no path", the C# option.

  Neither the entry's cause nor its work asks for a change to `planparser.RefScope` or `RefFile`. quarry's `Glyph.UnitPath` already returns false for Python (`quarry@v0.5.0/glyph/unitpath.go:23`), so leaving them unchanged leaves no gap.
- **W2** is built by C5.

**Findings:** none. Every change traces to W1 or W2 or is forced by a traced change, and both goal points are built.

Tool calls: none. My inherited context already held the diff, the board entry, `scope.go`, `alphabet.go`, `targetdirs.go`, quarry's `unitpath.go` and the commit log. I created no throwaway repository.
