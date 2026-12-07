# Language-neutral card seeds, the typescript-test-files scope kind and the typescript row

`typescript-scope-row` · Task · feature, gate, parsers

Decision record: [Sketch](decision-typescript-scope-row.md)

Depends on: [`import-closure-node-dist`](design-import-closure-node-dist.md), [`counter-kind-registry`](design-counter-kind-registry.md), [`glyph-alphabet-neutral`](design-glyph-alphabet-neutral.md)

Filed from the Sketch `typescript-support`.

Takes: importimpact's derivation and Reader from import-closure-node-dist; the node-dist kind; the vitest counter. D4's criterion seeds on the typescript row, so this part also writes the row of D1 and D2's values but three, which typescript-red-first-docs, npm-lock-dependency-kind and quarry-typescript-alphabet set: red_first stays none until typescript-red-first-docs sets typescript-checkout, farm dependencies stay none until npm-lock-dependency-kind sets npm-lock, and plan.glyph_alphabet stays unset until quarry-typescript-alphabet adds it (D15). typescript-red-first-docs lists D1 and D2 and carries their criterion once the row is whole.
Delivers: D4 whole: a plan kind's registry entry may supply a seeder; seedsCSharp and seedsPython go, the csharp and python entries keep their mapping as their seeder; a none-kind plan seeds through the hub row's plan kind or by path; deriveDotnetScope and derivePythonScope read the one seed shape. D9 whole: internal/typescriptimpact (new) reading import, export-from, side-effect import, literal import() and require() specifiers with comments and other strings dropped, bundler resolution with extension substitution and index files, compilerOptions.paths through baseUrl and the extends chain, bare specifiers as packages, test files by the row's suffixes, and the Whole cases for runner configs, a package-extending or nested paths/baseUrl tsconfig, and a root package.json with imports or workspaces; the test-side rule for test, tests and __tests__ directories; the typescript-test-files scope kind in langtable and gatecli's scope registry; typescriptimpact in the literal scan's exempt set. D1 and D2 in part: the typescript row in languages.yaml with its files, gate (scope typescript-test-files, own_as_diff, card_as_diff, test_unit, red_first_shared_build false, build_cache none, extras none), plan (kind none, formatter none, test_files) and farm (toolchain node-dist, programs, version_pattern, program_path, run_settings) values.
Exports: typescriptimpact's reader, called by gatecli typescriptscope.go in this part; the plan kind seeder field, called by gatecli scopekind.go's scope derivation in this part; the typescript row, read by langtable's table load and every registry's coverage test in this part.

The part changes these packages:

- internal/typescriptimpact (about 1300 changed lines)
- internal/gatecli (about 255 changed lines)
- internal/planparser (about 115 changed lines)
- internal/langtable (about 90 changed lines)
