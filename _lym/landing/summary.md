# Plans cite TypeScript through quarry v0.6.0

A plan for a TypeScript repository can now name symbols by glyph, not only by file path.
quarry v0.6.0 adds a `typescript` glyph alphabet whose unit is a file's repository-relative path:
`src/shop/cart.ts#` is the file itself, and `src/shop/cart.ts#Cart.add` is a declaration in it.

## What changes

- **quarry pin** rises from v0.5.0 to v0.6.0 (`go.mod`, `go.sum`; `tree-sitter-typescript` joins the indirect requirements).
  No caller of quarry needed adapting.
- **The `typescript` row** in `internal/langtable/languages.yaml` sets `plan.glyph_alphabet: typescript`.
  Its plan kind stays `none`, so a TypeScript plan runs the glyph checks every alphabet shares and no kind-specific checks.
- **`alphabetCodes`** in `internal/planglyph/alphabet.go` gains the `typescript` entry:
  - a head's owner chain reaches `quarry.Name` dotted, since a TypeScript member head never states its class;
  - a Rename pair's new head is the old head with its identifier swapped past any leading decorators,
    under the old symbol's file and owner chain;
  - a re-sign is accepted when quarry names the target itself, since a TypeScript member id carries no parameter list;
  - no unit holds a member through the self glyph alone, because a TypeScript unit is a path and a file scope covers it.

  TypeScript has no minted ids and no re-sign rebinding, the same as Python.
- **Rename matching:** a Go, Python or TypeScript Rename now finds the old name as a whole identifier,
  where `$` is part of a name.
- **Shared helpers renamed:** `pythonOwner` is now `dottedOwner` and `pythonRenameDeclaration` is now
  `headRenameDeclaration`. The status-vocabulary allowlist follows.
- **The glyph alphabet scan** now also flags `glyph.TypeScript` outside the alphabet registry and the plan kinds.
- **Docs:** `docs/languages.md` names the `typescript` alphabet and its file-path units,
  `docs/typescript-hub.md` says a `--card` scope starts from the files cards name by path or by glyph,
  and the `planparser` package doc covers typescript refs and how a `none`-kind plan seeds them.

## Design decisions

- The plan kind stays `none` and gets no TypeScript kind of its own.
  The `none` seeder already seeds a glyph target by the file its unit names when that file is one of the row's source files.
  With the alphabet set, a member glyph, a file self glyph and a `plan:` handle all seed their file.
- The sites that read `Glyph.UnitPath` need no change for a TypeScript unit, which is a file and not a directory.
  The Go-only checks are gated on the go plan kind or on Go file names,
  and the shared ones already treat a unit with an extension as a file.
- A directory spelled as a self glyph, such as `src/shop#`, fails the TypeScript alphabet's extension rule,
  so it parses in the Go unit alphabet and covers the directory.
- Decorators are skipped by a small scanner of our own, `internal/planglyph/typescript_decorators.go`,
  because quarry's signature for a decorated member opens at its first decorator.

## Tests

- `TestGlyphChain_TypeScript` (new) runs typescript plans over a fixture under
  `internal/planglyph/testdata/typescriptchain`: resolve, both plan gates, done-checks, drift and the scope guard.
- `TestTypeScriptDecoratorsEnd` (new) pins where a head's leading decorators end,
  and `TestRenameSignature` gains `$` names.
- `TestCardSeeds` seeds a TypeScript member glyph, file self glyph and `plan:` handle by their file.
- The alphabet coverage, alphabet scan and language table tests cover the `typescript` row.

## To check by hand

Both points below are handled in the diff and covered by the tests named above; they merit a reader's eye.

- A TypeScript member whose name starts or ends with `$`, such as `items$` or `$reset`, must rename.
  See `indexIdentifier` in `internal/planglyph/handle.go`, which Go and Python renames share.
- Renaming a decorated method must not swap a name that its decorator holds, as in `@HostListener('click') click()`.
  See `typeScriptRenameDeclaration` and the hand-written scanner in `internal/planglyph/typescript_decorators.go`,
  which is not a TypeScript parser.

## Merge danger

**Door:** two-way
**Blast radius:** plans
