# Plans cite TypeScript through quarry v0.6.0

A plan for a TypeScript repository can now name symbols by glyph, not only by file path.
quarry v0.6.0 adds a `typescript` glyph alphabet whose unit is a file's repository-relative path:
`src/shop/cart.ts#` is the file itself, and `src/shop/cart.ts#Cart.add` is a declaration in it.

## What changes

- **quarry pin** rises from v0.5.0 to v0.6.0 (`go.mod`, `go.sum`; `tree-sitter-typescript` joins the indirect requirements).
  The public API lym calls keeps its shape from v0.5.0 to v0.6.0.
  `glyph.TypeScript` and the `unit_extension` parse reason are new,
  `Glyph.UnitPath` answers a TypeScript unit as a file path,
  and `Resolve`, `Expand`, `Name`, `Enclose` and `Delta` answer TypeScript files.
  Nothing in lym needed adapting.
- **The `typescript` row** in `internal/langtable/languages.yaml` sets `plan.glyph_alphabet: typescript`.
  Its plan kind stays `none`, so a TypeScript plan runs the glyph checks every alphabet shares and no kind-specific checks.
- **`alphabetCodes`** in `internal/planglyph/alphabet.go` gains the `typescript` entry:
  - a head's owner chain reaches `quarry.Name` dotted, since a TypeScript member head never states its class;
  - a Rename pair's new head is the old head with its identifier swapped, under the old symbol's file and owner chain;
  - a re-sign is accepted when quarry names the target itself, since a TypeScript member id carries no parameter list;
  - no unit holds a member through the self glyph alone, because a TypeScript unit is a path and a file scope covers it.
  TypeScript has no minted ids and no re-sign rebinding, the same as Python.
- **Shared helpers renamed.** Python and TypeScript now share the owner and rename-declaration helpers,
  so `pythonOwner` is now `dottedOwner` and `pythonRenameDeclaration` is now `headRenameDeclaration`.
  The status-vocabulary allowlist follows the rename.
- **The glyph alphabet scan** now also flags `glyph.TypeScript` outside the alphabet registry and the plan kinds,
  as it already does for C# and Python.
- **Docs:** `docs/languages.md` names the `typescript` alphabet and its file-path units,
  `docs/typescript-hub.md` says a `--card` scope starts from the files cards name by path or by glyph,
  and the `planparser` package doc lists typescript among the alphabets `ParseRef` handles.

## Design decisions

- The plan kind stays `none` and gets no TypeScript kind of its own.
  The `none` seeder already seeds a glyph target by the file its unit names when that file is one of the row's source files.
  With the alphabet set, a member glyph, a file self glyph and a `plan:` handle all seed their `.ts`/`.tsx` file.
- Every lym site that reads `Glyph.UnitPath` was checked against a TypeScript member glyph, whose unit path is a file, not a directory.
  The go-only checks (delete order, caller coverage, Go test-file and external-test-unit reads) are gated on the go plan kind or on Go file names, so TypeScript plans never reach them.
  The shared sites (scope coverage, redundancy, file-versus-member gate, sibling listing) already treat a unit with an extension as a file.
- A directory spelled as a self glyph, such as `src/shop/#`, fails the TypeScript alphabet's extension rule,
  so it parses in the Go unit alphabet and covers the directory, as a directory path does on every row.

## Tests

- `TestGlyphChain_TypeScript` (new) runs typescript plans over a TypeScript fixture under `internal/planglyph/testdata/typescriptchain`.
  It covers resolving a class member, a class, a file function and a file self glyph;
  a missing member;
  a Create handle canonicalized into its class and done once built;
  a rejected handle body;
  a method rename;
  a delete not yet made;
  a re-sign accepted and one that renames;
  drift rewriting a renamed method;
  and the scope guard covering by member, file and directory.
- `TestCardSeeds` now seeds a typescript plan's member glyph, file self glyph and `plan:` handle by their file on a TypeScript hub.
- `TestAlphabetCodes_CoverEveryTableAlphabet` and the alphabet scan's row check now cover the `typescript` row.
- The language table's plan-facts test expects the row's new alphabet.

## Merge danger

**Door:** two-way
**Blast radius:** plans
