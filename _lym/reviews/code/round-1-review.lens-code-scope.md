```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the goal points and added entries in the decision record.

**Per change: the decision it traces to**
- C1, `go.mod` and `go.sum` quarry pin from v0.5.0 to v0.6.0, with `tree-sitter-typescript` added as indirect: traces to Goal "Takes"/"Delivers", the quarry pin. Commit a4711c94b says quarry's v0.5.0 to v0.6.0 changes were read and nothing needed adapting.
- C2, `internal/langtable/languages.yaml` `glyph_alphabet: typescript` and the reworded `kind` comment: traces to Goal "Delivers", the typescript row's `plan.glyph_alphabet`.
- C3, the `internal/langtable/langtable_test.go` plan-facts row: forced by C2.
- C4, the `internal/planglyph/alphabet.go` `glyph.TypeScript` entry, `typeScriptResignWay` and the `noUnitHold` doc: traces to Goal "Delivers"/"Exports", the `alphabetCodes` entry read by `codeOf` through the row. It has no minted ids and no re-sign rebinding: `resignNamesTarget` is used and `ResignsMembers` stays false under the `none` kind.
- C5, the renames `pythonOwner`→`dottedOwner` and `pythonRenameDeclaration`→`headRenameDeclaration` (`alphabet.go`, `handle.go:127-143`) and the `status_enforcement_test.go:80` allowlist key: forced by C4. Both helpers now serve two alphabets, so a Python-only name would be wrong, and the allowlist key follows the rename. This is not unrequested scope.
- C6, `TypeScript` added to `scannedAlphabets` in `alphabetscan_enforcement_test.go:28-32`: forced by C2. PATTERN-language-table says "the scan fails when an alphabet a row names, other than Go, is missing from its list".
- C7, `internal/planglyph/glyphchain_typescript_test.go` with the `testdata/typescriptchain` fixtures, plus commit b4d05a273's test spelling fix: traces to Acceptance criteria D15, the glyph chain test resolving a class member and a file self glyph. It is also forced by C4.
- C8, the `internal/planparser/seed_test.go` TypeScript row: traces to Acceptance criteria D15, which asks that D4's planparser test seed a none-kind plan from a glyph target's file.
- C9, `internal/planparser/doc.go:125,138`: forced by C2. The doc would be stale on `ParseRef` alphabets and on none-kind glyph checks.
- C10, `docs/typescript-hub.md:27`, a `--card` scope from glyphs: forced by C2. A `--card` scope can now start from glyph targets, which `seedByPath` maps to their file.
- C11, `docs/languages.md:62-63`: traces to Goal "Delivers", docs/languages.md's row naming the alphabet.

**Per decision: the changes that build it**
- Goal, the quarry pin v0.5.0→v0.6.0, with its changes read and adapted to: C1.
- Goal, the `alphabetCodes` typescript entry (file-path units, the file as self glyph, no minted ids, no re-sign): C4, with C5 forced by it.
- Goal, the typescript row's `plan.glyph_alphabet`: C2.
- Goal, docs/languages.md's row naming the alphabet: C11.
- Goal "Exports", the entry read by `codeOf` through the row: C2 and C4.
- Added after Discussion (parent), npm and vitest facts stay unpinned: no change builds it, and none is needed in this part. The entry governs the D11, D13 and D14 tests of other parts and asks nothing of D15.
- Added after Discussion (arbiter), F1, the four facts with their fallbacks: no change builds it, and none is needed in this part. It amends the record's Constraints for D11, D13 and D14, which are outside this part.

**Findings**
None. Every hunk traces to a goal point or is an edit a traced change forces. Every goal point of this part is built. The two added entries ask nothing of this part. No `Pattern-Departure:` trailer is present or needed.

Tool calls: none. I created no throwaway repositories.
