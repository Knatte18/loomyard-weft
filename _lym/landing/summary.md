# Language-neutral card seeds and the TypeScript scope kind and row

A third language would otherwise need its own seed flag, seed type and seed function in `planparser`,
and its own copy of the import-closure scope in `gatecli`.
This change makes card seeding a plan-kind concern with one seed shape,
then adds TypeScript as a scope kind and a language row built on that and on the shared import closure.

## Card seeds

- `planparser.CardSeeds(plan, cards, hub)` replaces `CardCSharpSeeds` and `CardPythonSeeds`.
  A plan kind's registry entry may supply a seeder: `csharp` and `python` keep their current mappings as their seeders,
  and the `seedsCSharp` and `seedsPython` flags are gone.
- A plan of kind `none` seeds through the hub row's plan kind.
  When that kind is `none` too, it seeds by path: every card path with a file extension,
  and every glyph whose unit is a source file of the hub's row.
  A kind with no seeder, such as `go`, seeds nothing.
- `planparser.Seed` (`Ref`, `File`, `Names`) is the one shape.
  `dotnetimpact.DeriveCards` reads `Names` as type names, and `importimpact.DeriveSeeds` takes the seeds directly,
  so `importimpact.Seed` and the per-language seed types are gone.
- In `gatecli`, `cardSeeds` reads a `--card` call's seeds for every narrowing kind.
  The Python scope moved from `pythonscope.go` into `importscope.go` as the scope of any import-closure kind,
  which the `python-test-files` and `typescript-test-files` entries of `scopeKinds` both use.

## The typescript-test-files scope kind

`internal/typescriptimpact` is TypeScript's import reader over `internal/importimpact`.

- Its lexer drops comments and the text of string, template and regular expression literals.
  It reads the specifiers of `import ... from`, `export ... from`, side-effect `import '...'`,
  and `import(...)` and `require(...)` with a lone string literal argument.
- A relative specifier resolves as TypeScript's `bundler` resolution does:
  as written, with each source extension, and its `index` file, the last two also as declaration files.
  `.js` also tries `.ts` and `.tsx`, `.mjs` tries `.mts` and `.cjs` tries `.cts`, and every file found counts.
- A bare specifier that matches a `compilerOptions.paths` pattern of the tier's `tsconfig.json` resolves through its targets,
  against `baseUrl` when set and else against the file that declares `paths`.
  The reader follows the `extends` chain through relative paths and reads tsconfig files as JSON with comments and trailing commas.
- Beside the shared fallbacks, a derivation runs whole, naming the reason, for a changed `vitest.config.*`, `vite.config.*` or `vitest.workspace.*`;
  a tier `tsconfig.json` chain that extends a package;
  another `tsconfig*.json` in the tier's directory or below, outside the row's tool paths, that sets `paths` or `baseUrl`;
  and a root `package.json` that sets `imports` or `workspaces`.
- The test side of a diff is a test file of the row, or any file under a `test`, `tests` or `__tests__` directory.
- `internal/typescriptimpact/` joins the literal scan's exempt set, as the other scope kinds' packages do.

## The typescript row

`languages.yaml` gains the `typescript` row:
source extensions `.ts`, `.tsx`, `.mts` and `.cts`; tool paths `node_modules`, `coverage` and `.vitest`;
build configuration `package.json`, `package-lock.json` and `tsconfig.json`;
scope `typescript-test-files` with `own_as_diff`; plan kind and formatter `none` with the `.test` and `.spec` suffixes of each extension;
and a farm block on the `node-dist` toolchain with npm's offline run settings.
Its red-first kind and farm dependency kind are `none`, and it names no glyph alphabet:
the `typescript-checkout` red-first kind, the `npm-lock` dependency kind and quarry's TypeScript alphabet come in later changes.

## Design decisions

- A plan of a kind other than `none` seeds only on a hub whose row names the same kind,
  so a C# plan on a Python hub still runs its `--card` call whole, as before.
  The fallback line now names the hub's row rather than a language: `seeds no targets of the <row> row from its cards`.
- With `baseUrl` set, a bare specifier also resolves against it, as TypeScript does.
  This only adds edges, so it can select more tests and never fewer.
- `.jsx` also tries `.tsx`, the remaining entry of TypeScript's substitution table.
- The tsconfig files the tier's own `extends` chain reads are exempt from the "other tsconfig sets `paths`" fallback,
  so a `paths` alias declared in an extended base file in the tier's directory narrows instead of running whole.
- The tree's settings turn only a derivation that narrows into a whole one:
  a change of inert files alone stays the empty scope on a workspaces root.
- The row's farm block makes `typescript` a farm language now, served with `node-dist` and no dependency kind.
- Adding `.ts`, `.tsx`, `.mts` and `.cts` to the shell guard extensions, and the three npm and TypeScript files to the build configuration names,
  applies on every hub, since those sites read every row.

## Tests

- `planparser`'s `TestCardSeeds` replaces the C# and Python seed tests with one table over hub rows:
  a `none` plan on the `dotnet` and `python` rows seeds what those rows seeded before, and one on the `typescript` row seeds its card paths.
- `typescriptimpact`'s `TestDeriveChanges` runs a fixture tree through relative imports, `.js` endings onto `.ts` and `.tsx`, `index` files,
  a dynamic import, `require` and a `paths` alias through `extends`,
  and runs whole for a changed runner config, a changed `package.json`, a `workspaces` root,
  a nested `tsconfig.json` declaring `paths` and a tier config extending a package.
  `TestReader_Imports` and `TestReader_TestSide` pin the lexer's specifiers and the test side.
- `langtable`'s shipped-row tests gain the `typescript` row's gate, plan, test-file and farm facts.

## Merge danger

**Door:** two-way
**Blast radius:** gate
