---
round: 1
focus:
  - "internal/typescriptimpact/lex.go and reader.go: does the specifier reader keep every literal import, export-from, side-effect import, import() and require() specifier, and drop the rest, across regex-versus-division, nested template substitutions, TSX/JSX text, type-position imports and unterminated constructs? Look for a case that silently swallows later imports."
  - "internal/typescriptimpact/resolve.go: do relative resolution (as written, extensions, index files, .js/.mjs/.cjs substitution, adding every file found) and paths pattern matching (precedence, wildcard, baseUrl or declaring-config base) match D9, including deleted or renamed targets?"
  - "internal/typescriptimpact/tsconfig.go: are JSON-with-comments parsing, the relative extends chain (arrays, cycles, missing files, inherited paths and baseUrl) and read or parse failures handled so the derivation never silently narrows?"
  - "internal/typescriptimpact/derive.go and internal/importimpact/derive.go: is each Whole case of D9 and the shared cases reached with a reason (runner configs, package extends, nested tsconfig outside tool_paths, root package.json imports or workspaces), with the tier dir other than the repo root, and does the test, tests and __tests__ test-side rule hold?"
  - "internal/planparser/seed.go, plankind.go and internal/gatecli/scopekind.go, importscope.go: do csharp, python and none-kind plans on dotnet and python rows seed what they seeded at the review base, does a none-kind plan on a hub whose row kind is none seed by path as D4 says, and does the go kind seed nothing?"
  - "Deleted internal/planparser/csharpseed_test.go and pythonseed_test.go against internal/planparser/seed_test.go: is every assertion of the removed tests still held, no looser?"
  - "internal/langtable/languages.yaml typescript row and langtable_test.go: does each value match the Goal's list (including red_first none, no farm dependencies, no glyph alphabet), is typescriptimpact in the literal scan's exempt set, and was any existing assertion widened?"
  - "docs/languages.md, docs/overview.md, package docs and _lym/landing/summary.md: are their claims borne out by the diff, including the Merge danger call?"
---

Seed focus drawn from the decision record, the commit messages and the changed-file list; no code was reviewed.
