```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with one concrete input.

**Per function or branch: the case run, and the result**

- **`planparser.CardSeeds`**
  - `none` plan on the dotnet hub: kind is none, so it takes the hub's `csharp` seeder, `cSharpSeed`, as the base did. Correct.
  - `python` plan on the dotnet hub: kinds differ, so it returns nil and false, as the base did. Correct.
  - `go` plan on the go hub: the kinds match but `planKinds[go].seed` is nil, so nil and false. Correct.
  - Unknown language `rust` on the dotnet hub: `Row()` is not found, so the kind is none and it takes the hub's seeder. Same as the base `kind()`. Correct.
  - `typescript` plan on the python hub: kind none takes `pythonSeed`. `pythonimpact`'s `seedFile` then gives whole for a `.ts` file, which is conservative. Correct.
  - `typescript` plan on the typescript hub: none on none uses `seedByPath`. Correct.
- **`planparser.seedByPath`**
  - `src/lib/math.ts` gives that file. `src/lib` gives no File, and `DeriveSeeds` then runs whole.
  - `package.json` gives that file, and `seedFile` then runs whole.
  - `src/a.ts#` on a plan with no alphabet: `refUnit` returns the body as a path, so the File is `src/a.ts#`. `seedFile` sees the extension `.ts#` and runs whole, which is conservative. The base `RefFile` did the same, since `canonicalizeCard` only runs with an alphabet.
  - All correct.
- **`cSharpSeed` and `pythonSeed`**: only the field rename and the unused row parameter changed. The mapping is unchanged. Correct.
- **`importimpact.DeriveSeeds`**
  - Seed with an inert File and no Names: skipped, so the scope is empty. Same as the base.
  - Seed with neither File nor Names: whole.
  - Seed with Names only: the names resolve.
  - Seed with both File and Names never occurs in practice; it would now take both, which is a superset.
  - Correct.
- **`importimpact.SkipsDir`**: `.git`, `node_modules` and `src` give true, true and false. Same as the base inline check. Correct.
- **`gatecli.cardSeeds`**
  - Non-card form: nil, false, nil.
  - Unknown card: the error propagates.
  - Unseeded: prints a line naming `hub.Name` and returns whole.
  - Correct.
- **`gatecli.deriveImportScope` and `importScope` / `importShare`**: the same logic as the deleted `pythonScope` / `pythonShare`, with the derivations injected. The whole, NoTestFile, empty and files branches all check out. Correct.
- **`dotnetimpact.DeriveCards`**: the rename from Types to Names only. Correct.
- **`pythonimpact.DeriveCards`**: passes the seeds straight through, and the name resolver is unchanged. Correct.
- **`typescriptimpact.newReader`**
  - No tier `tsconfig.json`: nil mapping, then the other-tsconfig walk.
  - Chain that extends a package: returns that reason before the walk.
  - Unreadable chain file: returns the `cannot read` reason.
  - Root `package.json` absent: no reason. Present with `workspaces`: reason.
  - A `Stat` error other than not-exist reads as an absent tier config. The scan would then fail and run whole anyway.
  - Correct.
- **`withTreeFallback`**
  - Fallback set with an empty scope from an inert-only change: stays empty.
  - Fallback set with NoTestFile: whole.
  - Fallback set with Files: whole.
  - Derivation already whole: kept.
  - Correct.
- **`configReader.readChain`**
  - `./tsconfig.base`: `Stat` fails, so it appends `.json` and reads it.
  - Cycle A→B→A: the second visit reads as empty, so it ends.
  - Absolute extends: used as is.
  - List extends: later entries win, then the file's own settings.
  - Missing file: a `cannot read` reason, so whole.
  - `paths` inherited from the base resolve against the base's directory, and `baseUrl` resolves against the file that declares it. This matches TypeScript.
  - Correct.
- **`extendsEntries`**: absent, `""`, a string, a list, and a number (error, so whole). Correct.
- **`compilerPaths.overriddenBy` and `mapping`**
  - `baseUrl` `.` in the base file plus `paths` there: targets join the base dir.
  - `paths` only: targets join `pathsDir`.
  - A target outside the tree becomes `../x`, and `candidates` returns nil for it.
  - Correct.
- **`pathMapping.targets`**
  - `@config`: the exact match wins over the wildcards (`break`).
  - `@lib/math` against `@lib/*` and `*`: the longest prefix wins.
  - With `baseUrl` set, a bare `zod` also tries `zod.ts` at `baseUrl`. That only adds edges.
  - Correct.
- **`resolver.candidates` / `filesOf`**
  - `./math.js`: tries `math.ts`, `math.d.ts`, `math.tsx` and `math.d.tsx`.
  - `./lib`: tries `lib/index.ts` and the other index files.
  - `.mjs` tries `.mts`. `.jsx` does not also match the `.js` rule, so there is no false cut.
  - A specifier climbing above the tree: nil.
  - A deleted seed `gone.ts` is in `known`, so `./gone` resolves to it.
  - Correct.
- **`otherPathsReason`**
  - The tier `tsconfig.json` and its in-tree base are both in `visited` and skipped; the paths match because both sides are cleaned by `filepath.Join`.
  - A nested `packages/ui/tsconfig.json` with `paths`: reason.
  - A `tsconfig` under `node_modules`: skipped.
  - An unreadable `tsconfig`: reason.
  - Correct.
- **`packageReason`**: absent, `workspaces`, `imports`, `null` (no reason), and an array (`cannot read`, so whole). Correct.
- **`readJSONC`, `dropComments`, `dropTrailingCommas`, `stringEnd`**: a comment, trailing commas, `"https://x"` inside a string, an escaped quote, and an unterminated `//` at the end of the file. Correct.
- **`Reader.ForcesWhole`**: `web/vitest.config.ts` and nested `a/vite.config.mts` give true; `vitest-utils.ts` gives false. Correct.
- **`Reader.TestSide`**: `src/__tests__/u.ts` is true and `src/testing/u.ts` is false. Correct.
- **`lex` and `specifiers`**
  - Statement imports and exports, side-effect imports, literal `import()` and `require()`, comments, strings, nested templates and division after `)` are all correct.
  - Misreading a regex as division, or a JSX closing tag `&lt;/div&gt;`, stays bounded to the line, because `skipRegex` and `readString` stop at a newline.
  - Two cases are wrong; see the findings below.

**Findings**

1. **LOW, design.** `internal/typescriptimpact/lex.go:68-70,104-109` (`next`, `readTemplate`, block-comment branch). A stray backtick or `/*` in TSX/JSX text opens a template or comment that runs to the end of the file. JSX text is not a JavaScript context, so this happens in practice; for example, `&lt;p&gt;press ` key&lt;/p&gt;` and `&lt;p&gt;/* note&lt;/p&gt;` each start one. Every `import()` or `require()` after that point is silently dropped, and the closure loses edges, so the scope narrows and misses tests. Strings and regexes are bounded to their line (`lex.go:138`, `lex.go:202`), but templates and block comments are not. The same happens after a regex misread as division, such as `if (a) /`/.test(s)`, when the regex holds a backtick.
   - Evidence: `lex.go:104-109` stops a block comment only at `*/` or the end of the source, and `lex.go:155-172` stops a template only at a backtick or the end.
   - Fix: run the file whole when the lexer ends inside an unterminated template or block comment, by having `specifiers` report an unterminated literal so the derivation falls back. Alternatively, bound an unclosed template at the next statement-level `import`. At minimum, list the case in the package doc's Bound.

2. **NIT, design.** `internal/typescriptimpact/lex.go:258` (`specifiers`). The property-access guard `isPunct(i-1, ".")` also fires after spread `...`. So `[...require('./x')]` and `{...await import('./x')}`-style calls lose their specifier, and the importing file drops that edge silently.
   - Evidence: `lex.go:258` checks only that the previous token is `.`, and `...` lexes as three `.` tokens through the default branch at `lex.go:101-103`.
   - Fix: treat `import` or `require` as a property access only when the token before the `.` is not itself a `.`.

No other function or branch the diff changes gave a wrong result, a swallowed error or a state left inconsistent.

Tool calls:
1. Grep of `planLanguage` and `canonicalizeCard` in `internal/planparser`: to check whether a `none` plan's path refs are rewritten to self glyphs (`src/a.ts#`) before `seedByPath` reads them. My context lacked `planLanguage`'s body and the condition that triggers `canonicalizeCard`.

No throwaway repository was created.
