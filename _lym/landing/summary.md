# Add the TypeScript language row and its import-closure test scope

Adds a `typescript` row to `languages.yaml` and a `typescript-test-files` scope kind,
so a computed, `--base` or `--card` gate call on a TypeScript hub runs the vitest test files a change's imports reach.
It also replaces the C#-only and Python-only card seeding with one language-neutral form,
so a third language needs no new flag or seed type.

The row is partial: `red_first` and farm `dependencies` are `none`, and no plan glyph alphabet is set.

Two facts of the new row apply to every hub, not only TypeScript ones:

- the shell guard now refuses shell writes to `.ts`, `.tsx`, `.mts` and `.cts` files;
- the landing fix cap now counts `package.json`, `package-lock.json` and `tsconfig.json` as build configuration.

## Design decisions

- A plan kind may supply a seeder, and `planparser.CardSeeds` returns one `Seed` shape (`Ref`, `File`, `Names`).
  It replaces `CardCSharpSeeds`, `CardPythonSeeds` and `importimpact.Seed`.
- A `none`-kind plan seeds through the hub row's plan kind.
  When that is `none` too, as on TypeScript, it seeds by path:
  a path with a file extension, or a glyph whose unit is a source file of the hub's row.
- A plan of any other kind seeds only on a hub whose row names the same kind; otherwise the call runs whole.
- `dotnet-projects` keeps its own derivation.
  The Python and TypeScript kinds share `deriveImportScope` in `internal/gatecli/importscope.go`, which replaces `pythonscope.go`.
- `internal/typescriptimpact` reads source with its own lexer and no compiler.
  It follows the type check's `bundler` resolution, not vitest's runtime resolution through Vite.
  Where several files could satisfy a specifier, it takes all of them.
- A derivation that would narrow runs whole, with the reason, on tree settings the reader does not follow:
  a `tsconfig.json` chain that extends a package, cannot be read or spells `${configDir}` in `paths` or `baseUrl`;
  any other `tsconfig*.json` at or below the tier dir that sets `paths` or `baseUrl` or cannot be read,
  outside the row's tool paths and the other directories every scan skips;
  a root `package.json` that sets `imports` or `workspaces` or cannot be read.
  A changed runner config, `package.json` or `tsconfig.json` runs whole too.
- The narrowing can miss a file reached through a computed specifier, a vitest `setupFiles` entry,
  a read by path or a Vite-only `resolve.alias`, and a test file outside the row's suffixes.
  It can also miss an import Vite resolves to a file TypeScript's resolution does not reach.
  A stray backtick or `/*` that pairs with a later one also hides the imports between them.
  The package doc states these bounds; whole runs are what catch them.

## Test coverage

- `internal/planparser/seed_test.go`: a `none`-kind plan on the `typescript` row seeds from a card's paths,
  and on the `dotnet` and `python` rows it gets the same seeds as before.
- `internal/typescriptimpact/derive_test.go`: a fixture tree covers relative imports, `.js` endings onto `.ts` and `.tsx`,
  `index` files, dynamic imports, `require` and a `paths` alias through `extends`.
  It also covers the whole runs for a changed runner config, a changed `package.json`, a `workspaces` root
  and a nested `tsconfig.json` that declares `paths`.

## To check by hand

- With `baseUrl` set, `pathMapping.targets` in `internal/typescriptimpact/resolve.go`
  also resolves a bare specifier against it, whether or not a `paths` pattern matched.
  This goes beyond treating every unmatched bare specifier as a package.
  It matches the type check's resolution and only adds edges; the package doc states it.
- The resolution is tested on fixture trees; check it against a real TypeScript project with vitest.
- The row sends no npm packages to a farm.
  Check how a farm tier that needs `node_modules` behaves before relying on one.

## Merge danger

**Door:** two-way
**Blast radius:** hubs
