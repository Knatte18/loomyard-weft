---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/typescriptimpact/lex.go#readTemplate
    summary: A literal import() or require() argument written as a template with no substitution, such as import(`./x`), adds no edge, so the scope narrows past the file it names.
    fix: "In internal/typescriptimpact/lex.go, give a template that closes with no substitution a token kind of its own, holding its text with escapes read as readString reads them, instead of tokenValue. In specifiers, accept that kind as the argument in the import(...) and require(...) case only, beside tokenString. Add a row to TestReader_Imports in internal/typescriptimpact/reader_test.go whose source holds import(`./tpl`) and require(`./cjs`), wanting both specifiers."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/typescriptimpact/lex.go#regexAllowed
    summary: In a .tsx file the / of a closing tag such as </p> follows <, so regexAllowed opens a regular expression that swallows the rest of the line, a template's opening backtick included, which then pairs with a later backtick and hides the imports between.
    fix: "In internal/typescriptimpact/lex.go regexAllowed, add \"<\" to the punctuation after which a / divides, beside \")\", \"]\" and \"}\", so a closing tag's / lexes as punctuation. Add a row to TestReader_Imports in internal/typescriptimpact/reader_test.go with source \"const v = <p>a</p>{`x\\ny`};\\nconst m = await import('./after');\\nconst w = `z`;\\n\", wanting ./after."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/typescriptimpact/tsconfig.go#readChain
    summary: readChain reads any file it already read as empty, not only one in a cycle, so an extends list [A, B] whose entries both extend one base keeps A's paths where TypeScript ends on the base's paths through B.
    fix: "In internal/typescriptimpact/tsconfig.go, keep the files on the current extends path in a set of their own: readChain adds file on entry, removes it before it returns, and reads a file in that set as empty to end a cycle. Keep the visited set as the record of every file the chain read, which otherPathsReason still skips. Add a TestDeriveChanges row in internal/typescriptimpact/derive_test.go whose web/tsconfig.json extends [\"./a\", \"./b\"], where a.json and b.json both extend ./tsconfig.base and a.json sets paths {\"@lib/*\": [\"src/nowhere/*\"]}, changing web/src/lib/math.ts and wanting test/alias.test.ts among the selected files."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/typescriptimpact/tsconfig.go#compilerPaths.mapping
    summary: A paths target or baseUrl that spells TypeScript's ${configDir} template is joined to the declaring directory as literal text and resolves to no file, so every import through that alias drops out of the closure.
    fix: "In internal/typescriptimpact/tsconfig.go, have readChain return a whole-run reason naming the file when a paths target or the baseUrl it reads holds the text ${configDir}, as it does for a package extends, so the derivation never narrows past it. Name the ${configDir} text in one named constant. Add a TestDeriveChanges row in internal/typescriptimpact/derive_test.go whose web/tsconfig.json sets paths {\"@lib/*\": [\"${configDir}/src/lib/*\"]}, wanting the Whole Scope with that reason."
  - id: F5
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/typescriptimpact/resolve.go#pathMapping.targets
    summary: With baseUrl set, a bare specifier that matches no paths pattern also resolves against baseUrl, where the Goal's D9 says any bare specifier other than a paths match is a package and adds no edge; the change summary owns the addition, but no added entry or ruling licenses it.
    fix: "Two choices for the run's parent: keep the baseUrl resolution of an unmatched bare specifier, which only adds edges and keeps a baseUrl-relative import from narrowing the scope past its file, and record that as a ruling; or drop the m.hasBaseURL append in pathMapping.targets in internal/typescriptimpact/resolve.go, the doc.go sentence \"With `baseUrl` set, a bare specifier also resolves against it.\" and the matching summary bullet, accepting that such an import reads as a package."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/typescriptimpact/derive_test.go#deriveChanges
    summary: No test calls DeriveDiff; TestDeriveChanges re-assembles DeriveDiff's newReader, importimpact.DeriveChanges and withTreeFallback steps in its helper, so dropping withTreeFallback from DeriveDiff would let a workspaces or nested-paths tree narrow with every test green.
    fix: "Add one row that drives the public DeriveDiff in internal/typescriptimpact/derive_test.go: a committed tsTree with a workspaces root package.json, web/src/lib/math.ts edited in the working tree, and the base the commit, wanting the Whole Scope with the reason \"package.json sets workspaces\". Unverified: plankit.Repo writes files only and makes no git repository, so the row needs the git-backed fixture kit the package's other diff tests use, which was not read; that the row fails once withTreeFallback is dropped from DeriveDiff is unverified."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The Merge danger blast radius names gate, but the typescript row's shell guard extensions and build configuration names apply on every hub, so a wrong value also breaks the shell guard and the landing's fixer cap there.
    fix: "In _lym/landing/summary.md, change the line **Blast radius:** gate to **Blast radius:** hubs."
---

### [LOW] A template literal argument to import() or require() adds no edge

**Location:** internal/typescriptimpact/lex.go#readTemplate

**Issue:** `readTemplate` emits every closed template as `tokenValue`, and `specifiers` accepts only `tokenString` as the argument of `import(...)` and `require(...)`.
TypeScript resolves a template with no substitution as a literal specifier, so ``import(`./x`)`` names a file the type check reaches and the closure misses.
The derivation then narrows past that file with no fallback.

### [LOW] A JSX closing tag opens a regular expression

**Location:** internal/typescriptimpact/lex.go#regexAllowed

**Issue:** `regexAllowed` allows a regular expression after any punctuation but `)`, `]` and `}`.
In a `.tsx` file the `/` of `</p>` follows `<`, so `skipRegex` swallows the line up to the next `/` or its end.
A template's opening backtick on that line is lost, its closing backtick on a later line then opens a template, and that template runs to the next backtick in the file, hiding the imports between.
The package doc's bound names a stray backtick in the source, not one the lexer's own misreading creates.

### [LOW] A shared base in an extends list reads as empty the second time

**Location:** internal/typescriptimpact/tsconfig.go#readChain

**Issue:** `readChain` marks every file it reads in `visited` and returns an empty `compilerPaths` for a file already there.
A file reached twice without a cycle, as a base that both entries of an extends list extend, contributes nothing on its second read.
TypeScript applies the second entry's whole chain, base included, so its `paths` win over the first entry's; the reader keeps the first entry's instead, and the mapping can resolve aliases to the wrong files.

### [LOW] ${configDir} in paths or baseUrl resolves to no file

**Location:** internal/typescriptimpact/tsconfig.go#compilerPaths.mapping

**Issue:** `mapping` joins each `paths` target to its directory with `filepath.Join`, and `readChain` does the same for `baseUrl`.
A value that spells TypeScript's `${configDir}` template is joined as literal text, names no file, and every import through it adds no edge.
The derivation narrows silently where it should run whole or resolve the template.

### [LOW] baseUrl resolution of an unmatched bare specifier goes beyond D9

**Location:** internal/typescriptimpact/resolve.go#pathMapping.targets

**Issue:** D9 resolves a bare specifier through `baseUrl` only as the base of a matched `paths` pattern's targets, and reads any other bare specifier as a package.
`pathMapping.targets` also adds the specifier joined to `baseUrl` for every bare specifier.
The change is safe, since it only adds edges, and it closes a narrowing D9's bound does not list.
Keeping it or dropping it is a choice the Goal's text settles against the code, so it needs the parent's ruling.

### [LOW] DeriveDiff's composition has no test

**Location:** internal/typescriptimpact/derive_test.go#deriveChanges

**Issue:** The test helper `deriveChanges` repeats `DeriveDiff`'s body against `importimpact.DeriveChanges` rather than calling `DeriveDiff`.
`TestDeriveCards` pins the tree fallback on the cards path through the public `DeriveCards`, but nothing pins it on the diff path.
A `DeriveDiff` that dropped `withTreeFallback` would narrow a workspaces or nested-paths tree and pass every test.

### [LOW] The blast radius names less than the change can break

**Location:** _lym/landing/summary.md

**Issue:** The summary's own Design decisions section says the new shell guard extensions and build configuration names apply on every hub.
`TestShipped_FilesFactsFeedTheSitesThatReadEveryRow` names the shell guard and the landing's fixer cap as sites that read them.
A wrong value there breaks those sites on every hub, not the gate alone.

## Rejected

- code-scope: the `.jsx` to `.tsx` substitution goes beyond D9. D9 cites TypeScript's extension substitution table as its source, and that table holds the `.jsx` entry.
- code-scope: trying declaration files goes beyond D9. The same cited table and the bundler resolution D9 names try `.d.ts` files, and a `.d.ts` file is a source file of the row.
- code-scope: the Goal's Exports line names `gatecli typescriptscope.go`, but the code lives in `importscope.go`. The export is the reader and the registry wiring, both present, and no other part reads that file name.
- code-affected-set: the `python` paragraph of `gatecli/doc.go` says the scoper names no farm language. That text is unchanged from the review base, and the typescript paragraph does not repeat it.

The lens reports are saved after this file.
Each lens report path already held a file, and the edit rules let a file be overwritten only after it is read, which would mean reading a prior round's file before this review was saved.
