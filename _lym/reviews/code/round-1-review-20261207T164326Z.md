---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/typescriptimpact/derive_test.go#deriveChanges
    summary: No test drives the exported DeriveCards or DeriveDiff; the test helper rebuilds their composition of newReader, the closure and withTreeFallback, so a DeriveCards that drops the tree fallback or mishandles seeds would silently narrow a --card run and pass every test
    fix: "In internal/typescriptimpact/derive_test.go (package typescriptimpact, so DeriveCards is reachable), add a tier0 table test TestDeriveCards over plankit.Repo(t, tsTree() plus each row's extra files). It calls DeriveCards(context.Background(), worktree, treeDir, seeds, typescriptRow, isMarkdown) with planparser.Seed values and compares with cmp.Diff. Rows: a seed {Ref: \"web/src/lib/math.ts\", File: \"web/src/lib/math.ts\"} selects Scope{Files: mathTests}; the same seed with package.json set to {\"name\": \"root\", \"workspaces\": [\"packages/*\"]} gives Scope{Whole: true, Fallback: \"package.json sets workspaces\"}; a seed {Ref: \"web/src\"} with no File gives Scope{Whole: true, Fallback: \"web/src names neither a file nor a module\"}. Expected values come from the literals above, never from calling newReader or withTreeFallback. DeriveDiff needs a git base and stays covered through the helper; leave that as it is."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/typescriptimpact/derive_test.go#TestDeriveChanges
    summary: No row pins the whole fallback when the tier tsconfig chain names a missing file or a tsconfig fails to parse, so a swallowed read error would narrow without the aliases and leave tests unrun
    fix: "Add a row to TestDeriveChanges whose extra sets web/tsconfig.json to {\"extends\": \"./missing\"}, with changed web/src/lib/math.ts. Expect Scope{Whole: true} whose Fallback opens with \"cannot read web/missing.json: \". Its tail holds the absolute temp worktree path, so substitute the worktree path as dotnetimpact's TestDeriveCards does with \"{worktree}\" (want Fallback \"cannot read web/missing.json: open {worktree}/web/missing.json: no such file or directory\"). Unverified: the exact os error text, which the fixer confirms by running the test."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/typescriptimpact/lex.go#readTemplate
    summary: A stray backtick or /* in TSX text, or in a regex misread as division, opens a template or block comment that runs to the end of the file, so every later import() and require() specifier is dropped and the scope narrows silently
    fix: "In lex.go, when readTemplate reaches the end of the source without a closing backtick, rewind the lexer to just past the opening backtick, emit that backtick as a tokenPunct and continue lexing as code. When the block-comment branch of next finds no */, emit / as a tokenPunct and advance one byte instead of jumping to the end. Add a TestReader_Imports row in reader_test.go with source \"const v = <p>press ` key</p>;\\nconst m = await import('./after');\\n\" wanting [\"./after\"]. In doc.go's Bound paragraph, add that a stray backtick or /* paired with a later one still hides the imports between them."
  - id: F4
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/typescriptimpact/resolve.go#pathMapping.targets
    summary: With baseUrl set, a bare specifier that matches no paths pattern also resolves against baseUrl, but the Goal reads any other bare specifier as a package that adds no edge; the change only adds edges and matches TypeScript, yet no ruling or trailer licenses it
    fix: "Leave the code in place and defer this finding to the run's parent. It rules either to keep the baseUrl fallback, which adds edges only and follows TypeScript's baseUrl resolution, or to drop it: remove the hasBaseURL append at resolve.go:141-143, the sentence at doc.go:19, and the summary's Design decisions bullet on baseUrl."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/planparser/doc.go:138
    summary: The package doc still says the files a none-kind plan's cards name by path seed a C# or Python test scoper, but CardSeeds now seeds a none plan through the hub row's plan kind, or by path on a hub whose kind is none
    fix: "Replace doc.go:138 with: \"A plan of the none kind runs no glyph check; its cards seed a test scoper through the seeder of the hub row's plan kind, or by path on a hub whose kind is none too.\""
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The Card seeds section claims cardSeeds reads a --card call's seeds for every narrowing kind, but go-packages narrows and never calls cardSeeds, reading cards by package as D4 keeps
    fix: "In _lym/landing/summary.md's Card seeds section, change \"`cardSeeds` reads a `--card` call's seeds for every narrowing kind\" to \"`cardSeeds` reads a `--card` call's seeds for the `dotnet-projects` kind and every import-closure kind\"."
  - id: F7
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/typescriptimpact/lex.go#specifiers
    summary: The property-access guard also fires after a spread, since ... lexes as three dot tokens, so [...require('./x')] loses its specifier
    fix: "In specifiers, change the guard `i > 0 && isPunct(i-1, \".\")` to `i > 0 && isPunct(i-1, \".\") && !(i > 1 && isPunct(i-2, \".\"))`, so a dot that ends a spread is no property access. Add the row source \"const a = [...require('./x')];\\n\" wanting [\"./x\"] to TestReader_Imports."
  - id: F8
    severity: NIT
    class: consistency
    origin: handler
    location: internal/typescriptimpact/doc.go:35
    summary: The doc says a change that selects nothing stays empty, but withTreeFallback turns a NoTestFile derivation, which selects no test file, into Whole; only a change of inert or tool-output files alone stays empty
    fix: "Replace doc.go:35 with: \"The tree's settings turn only a derivation that narrows whole, so a change of inert or tool-output files alone stays the empty scope.\""
---

### [MEDIUM] The exported TypeScript derivations are never driven by a test

**Location:** internal/typescriptimpact/derive_test.go#deriveChanges

**Issue:** `deriveChanges` rebuilds `withTreeFallback(importimpact.DeriveChanges(..., newReader(...)))` itself, and no test calls `DeriveCards` (`derive.go:40-46`) or `DeriveDiff` (`derive.go:24-28`). A `DeriveCards` that dropped `withTreeFallback`, or mishandled its seeds, would narrow a `--card` run on a workspaces root or a package-extending tsconfig and pass every test. Silent narrowing lands untested code.

### [LOW] The fallback to Whole on a tsconfig read failure is unpinned

**Location:** internal/typescriptimpact/derive_test.go#TestDeriveChanges

**Issue:** `readChain` (`tsconfig.go:124-162`) returns a `cannot read` reason for a missing or malformed chain file, and `newReader` returns it as the tree fallback. No row of `TestDeriveChanges` reaches that path, so a regression that swallowed the error would narrow without the aliases.

### [LOW] An unterminated template or block comment swallows later imports

**Location:** internal/typescriptimpact/lex.go#readTemplate

**Issue:** `readTemplate` (`lex.go:154-173`) stops only at a backtick or the end of the source, and the block-comment branch (`lex.go:60-65`) only at `*/` or the end. Strings and regexes stop at a newline (`lex.go:138`, `lex.go:202`). A stray backtick or `/*` in TSX text, such as `<p>press ` key</p>`, hides every later `import()` and `require()`. The closure then loses those edges and selects fewer tests.

### [LOW] Bare specifiers also resolve against baseUrl beyond the Goal's reading

**Location:** internal/typescriptimpact/resolve.go#pathMapping.targets

**Issue:** `resolve.go:141-143` appends `path.Join(baseURL, specifier)` for every bare specifier when `baseUrl` is set. The Goal reads any bare specifier that matches no `paths` pattern as a package. The change only adds edges, which errs toward running more tests, and the change description lists it as the writer's own call. Keeping it or dropping it is the parent's ruling.

### [LOW] The planparser package doc still ties none-kind seeding to C# and Python

**Location:** internal/planparser/doc.go:138

**Issue:** The line reads "the files its cards name by path seed a C# or Python test scoper". `CardSeeds` (`seed.go:476-500`) now sends a none-kind plan to the hub row's plan kind's seeder. On a hub whose kind is none too, `plankind.go` sends it to `seedByPath`.

### [LOW] The change description overstates which kinds call cardSeeds

**Location:** _lym/landing/summary.md

**Issue:** The summary says `cardSeeds` reads seeds "for every narrowing kind". `scopeKinds` (`scopekind.go:53-59`) shows `go-packages` narrowing through `deriveGoPackagesScope`, which never calls `cardSeeds`. D4 says the `go-packages` scope keeps reading cards by package.

### [NIT] A spread before require or import reads as a property access

**Location:** internal/typescriptimpact/lex.go#specifiers

**Issue:** The guard `isPunct(i-1, ".")` at `lex.go:258` cannot tell a property access from a spread, since `...` lexes as three `.` punct tokens (`lex.go:101-103`). So `[...require('./x')]` drops its specifier.

### [NIT] The package doc misstates which derivations keep the empty scope

**Location:** internal/typescriptimpact/doc.go:35

**Issue:** "a change that selects nothing stays empty" reads as the NoTestFile case, which `withTreeFallback` (`derive.go:71-76`) turns Whole. Only a change that derives the empty scope, of inert or tool-output files alone, stays empty.

## Rejected

- The Goal's Exports line names `gatecli typescriptscope.go`, and the diff puts the call in `importscope.go` and `scopekind.go`. The export is consumed as asked and only the file name differs, so this is no scope gap.
- tsconfig files the tier's own `extends` chain reads are exempt from the "other tsconfig sets paths or baseUrl" fallback. The acceptance criterion's "a `paths` alias through `extends`" needs that exemption, so it is no departure from D9.
- The deleted `csharpseed_test.go` and `pythonseed_test.go` lose no assertion. `TestCardSeeds` holds each row's behaviour no looser, and "a go plan seeds nothing" goes through the same `default` branch of `CardSeeds` on any non-go hub.
- I checked the Merge danger call. `two-way` holds, since the diff changes no record or board format, no config meaning and nothing pushed. `gate` covers the scope, seeding and farm-row effects. The shell-guard extension additions only add refusals, as PATTERN-language-table allows.
