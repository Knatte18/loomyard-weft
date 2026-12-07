```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds, I name the test that pins it, then list the gaps and redundant tests.

**Per critical behaviour, the test that pins it**

1. The `typescript` row's alphabet has a complete `alphabetCodes` entry (a missing entry panics in `codeOf`): `TestAlphabetCodes_CoverEveryTableAlphabet` (`internal/planglyph/alphabet_test.go:15`), which now reaches the row through `languages.yaml`.
2. A Create handle's owner reaches `quarry.Name` dotted, so canonicalization writes the right handle into card files (a wrong handle lands wrong code): `TestGlyphChain_TypeScript`, row "a Create handle of a method canonicalizes to a method of its class…" (`glyphchain_typescript_test.go:62-67`). It asserts the canonical `plan:src/shop/cart.ts#Cart.remove` and the done-check after the build.
3. A Rename pair's new head is the old head with its identifier swapped, under the old file and owner (`headRenameDeclaration` for TypeScript): row "a method renames to the canonical handle in its class…" (`:75-80`). It covers only a plain, undecorated method. Decorated heads, `$` identifiers, accessors, fields and namespace-nested owners are separate single cases, so their lack of a test is no finding under the rubric. Whether those head forms rename correctly belongs to code-correctness.
4. A re-sign is accepted only when `quarry.Name` names the target (`resignNamesTarget`): the rows "re-signed with an arrow validates clean" and "…a head that renames it is resign-head-mismatch at both gates" (`:87-95`).
5. A Create handle body the TypeScript alphabet rejects is refused (`rejectedBodyWay`, with `namesRejectedBodies` false): row "a Create handle body the TypeScript alphabet rejects is handle-name-failed" (`:68-73`).
6. The scope guard covers a created member by its glyph, file path, file self glyph or directory self glyph, and by nothing else (`selfGlyphHolds` is `noUnitHold`, and `RefScope` reads the TypeScript unit as a file): the "scope guard" subtest (`:154-188`).
7. Drift rewrites a renamed TypeScript member in a card: the "drift" subtest (`:133-152`).
8. The `none`-kind seeder seeds a TypeScript member glyph, file self glyph and `plan:` handle by their file on a TypeScript hub: `TestCardSeeds`, row `ATypeScriptPlanSeedsTheFileOfAPathOrAGlyphOnATypeScriptHub` (`internal/planparser/seed_test.go:153-163`).
9. `glyph.TypeScript` stays out of non-exempt files: the alphabet scan in `alphabetscan_enforcement_test.go`, whose `scannedAlphabets` now holds `TypeScript` and whose row check covers the `typescript` row.
10. The row's resolved alphabet: `TestShipped_PlanFactsResolveEachPlanLanguage` (`internal/langtable/langtable_test.go:109`).

**Findings**

- **LOW**, consistency, `internal/planparser/seed_test.go:154,161`: the new seed row's directory case is spelled `src/lib/#`, which neither alphabet parses.
  - quarry's `checkGoUnit` rejects the empty last segment (`ReasonUnitEmptySegment`), and the TypeScript alphabet rejects it too.
  - `seedByPath` therefore takes the raw-path branch: `refUnit` returns the body unparsed, and `path.Ext("src/lib/#")` is `""`.
  - The row passes because the ref is malformed, so it pins nothing about a directory self glyph.
  - A regression where a real directory self glyph (`src/lib#`, which `ParseRef` returns as a Go self glyph with `UnitPath` `src/lib`) seeded a file would pass this row.
  - The same commit range already corrected this spelling in the scope-guard test (`b4d05a273`, `glyphchain_typescript_test.go:166` uses `src/shop#`).
  - Fix: spell the row's ref `src/lib#`, want `{Ref: "src/lib#"}`.

No narrow test the diff adds needs merging. `TestGlyphChain_TypeScript` is one broad per-alphabet test with tables, the same shape as `TestGlyphChain_Python` (`glyphchain_python_test.go`). Its rows pin TypeScript-specific code or quarry's TypeScript answers, so I found no tautological or duplicated test.

Tool calls:
1. Read `glyphchain_python_test.go:200-300` and `TestAlphabetCodes_CoverEveryTableAlphabet`, to compare against the existing per-alphabet test shape and confirm what the coverage test asserts. My context had neither body.

I created no throwaway repositories.
