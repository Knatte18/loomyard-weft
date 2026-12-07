```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens, covering the tests of the diff: which test pins each behaviour that broke before or is critical, and whether the diff adds narrow tests.

**Per behaviour, the test that pins it:**

- **The fixed bug: a Python module self glyph `shapes.circle#` covers a method created in its module.** It broke before, so it needs a pin, and it has one. The row "its module self glyph covers it" in `TestGlyphChain_Python`'s scope guard subtest pins it (`internal/planglyph/glyphchain_python_test.go:271`). Breaking `pythonModuleHolds`'s equal-unit arm, or the `selfGlyphsHold` call in `report`, makes that row report `circleFile`.
- **A Python package self glyph `shapes#` covers a symbol of a module directly in it.** It broke before, and the row "its package self glyph covers it" pins it (`glyphchain_python_test.go:272`).
- **A subpackage self glyph `shapes.geo#` does not cover `shapes.circle`.** The new row "a subpackage of its package does not cover it" pins it (`glyphchain_python_test.go:275`). "another module does not cover it" (`:274`) pins the case of an unrelated module.
- **Go and C# get a `selfGlyphHolds` entry in the alphabet registry; a missing entry panics in `codeOf`.** `TestAlphabetCodes_CoverEveryTableAlphabet` pins it through its new `"selfGlyphHolds"` key (`internal/planglyph/alphabet_test.go:38`).
- **Under go and csharp, a self glyph still covers by path alone (`noUnitHold`).** The existing `TestScopeGuard_FileLevelCoverage` rows still pass, including "namespace self glyph covers no file under csharp" (`internal/planglyph/scope_test.go:99`). They pin only the file pass, not `noUnitHold`'s symbol path. This behaviour is not critical, so this is no finding.
- **A renamed symbol is covered by self glyphs only when both its old and new glyph are; a symbol-less file under a module self glyph is still reported.** No test pins either. Both affect only an informational, non-blocking finding (`scope.go` contract: "It stays informational, never blocking"). A break here lands no wrong code, loses no data and corrupts no record or run state. So under the lens these are single cases whose missing test is no finding.

**Narrow tests added:** none. The diff adds one row to an existing table and one key to an existing registry test's map, and it turns the two known-gap rows into positive rows in place (`glyphchain_python_test.go:262-276`). The diff removes no assertion; the two gap rows changed their expected value, which is the change the board entry asks for ("Update the module self glyph known-gap row").

**Findings:** none.

Tool calls: none made. I created no throwaway repositories.
