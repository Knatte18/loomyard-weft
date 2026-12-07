```yaml
lens: code-correctness
outcome: reported
```

I reviewed the code-correctness lens: for each function and branch the diff adds or changes, I ran one concrete input and checked the result.

**Functions and branches, the case I ran, and the result:**

- **`planparser.CardSeeds`**
  - A `none` plan on the `dotnet` hub dispatches to `cSharpSeed` and gives the same seeds as the base. Correct.
  - A `none` plan on the `python` hub dispatches to `pythonSeed`, same as the base. Correct.
  - A `none` plan on the `typescript` hub dispatches to `seedByPath`. Correct.
  - A `none` plan on the `go` hub finds a nil seeder and returns false. Correct.
  - A `csharp` plan on the `python` hub returns false. Correct.
  - A plan with no language resolves to the go row, so it returns false on `dotnet`, as at the base. Correct.
  - A plan whose language names no row resolves to `PlanNone`, then the hub's kind, as the base's `kind()` did. Correct.
  - A `typescript` plan on the `dotnet` hub uses `cSharpSeed`. Its `.ts` file then makes the derivation whole. Correct.
- **`seedByPath`**
  - `package.json` gives File, then whole downstream. Correct.
  - A directory path gives an empty seed. Correct.
  - A `plan:` handle under a `none` plan: `refUnit` reports not ok, so the seed is empty. Correct.
  - The `&&`/`||` precedence was checked. Correct.
- **`cSharpSeed` and `pythonSeed`:** only the shape changed (`Types` and `Module` became `Names`). Correct.
- **`importimpact.DeriveSeeds`:** an inert File with no Names is dropped, and a seed naming nothing is whole. Same as the base. Correct.
- **`dotnetimpact.DeriveCards`:** renames only. Correct.
- **gatecli `cardSeeds`, `deriveImportScope` and `importScope`:**
  - A non-card form gives nil seeds and runs `importScope`. Correct.
  - A card call that seeds nothing prints the reason and runs whole. Correct.
  - A `readCards` error is returned. Correct.
- **`newReader`**
  - No tier `tsconfig.json` leaves the mapping nil, and the other-paths and package checks still run. Correct.
  - A chain reason returns early. Correct.
  - A missing tier dir: the walk fails, giving "scan failed". The scan itself also fails, so the result is whole. Correct.
- **`withTreeFallback`:** each of empty, whole, NoTestFile and Files, with a fallback set and with none, gives the expected result. Correct.
- **`readChain`**
  - Extends `./tsconfig.base` gets `.json` appended. Correct.
  - A missing extended file gives a "cannot read" reason. Correct.
  - A package extends gives a reason. Correct.
  - A cycle ends. Correct.
  - `null`, `""` and `[]` extends add nothing. Correct.
  - A numeric extends gives a reason. Correct.
  - A diamond extends is wrong: see F2.
- **`compilerPaths.overriddenBy` and `mapping`:** `paths` resolve against `baseUrl` from anywhere in the chain, else against the file that declares `paths`. This matches TypeScript. Correct.
- **`pathMapping.targets`:** exact match wins, then the longest wildcard prefix. The `*` capture is correct, and a target outside the tree resolves to nothing. Correct.
- **`resolver.candidates` and `filesOf`**
  - `./math.js` resolves to `math.ts`. Correct.
  - `../src/lib` resolves to `index.ts`. Correct.
  - `.` from a root file is tried as `index.ts`. Correct.
  - `../` outside the tree gives nil. Correct.
  - A deleted target still resolves, because `closure` passes `known` with the seeds included (`closure.go:23-29`). Correct.
- **`Reader.ForcesWhole` and `TestSide`:** `vitest.config.ts` forces whole, and `test/helpers/setup.ts` is test-side. Correct.
- **Lexer and `specifiers`**
  - `import type … from` is read. Correct.
  - `export const from = 'z'` gives nothing. Correct.
  - `Array.from('x')` gives nothing. Correct.
  - `...require` is read. Correct.
  - `a?.require` gives nothing. Correct.
  - `import x = require()` is read. Correct.
  - Nested `${ {} }` is read. Correct.
  - An unterminated `` ` `` or `/*` hides no later import. Correct.
  - A string escape across a line continuation is read. Correct.
  - ``import(`./x`)`` gives nothing: see F1.
  - A JSX closing tag `</` is lexed as a regex start: see F4.
- **`otherPathsReason`:** the chain's own files are skipped, as are tool paths. Unreadable files and walk failures give a reason. Correct.
- **`packageReason`:** an absent file gives nothing, a BOM is stripped, a non-object gives a reason, and `workspaces` gives a reason. Correct.
- **`readJSONC`, `dropComments`, `dropTrailingCommas` and `stringEnd`:** an unterminated comment gives a JSON error, which becomes a reason. Correct.

**Findings:**

- **F1. LOW, design.** Location: `internal/typescriptimpact/lex.go`, `specifiers` (the `import(`/`require(` case) and `readTemplate`, which emits a no-substitution template as `tokenValue`.
  - A literal argument written as a template with no substitution, such as ``import(`./x`)`` or ``require(`./x`)``, adds no edge.
  - TypeScript resolves it, because `isStringLiteralLike` counts a template with no substitution.
  - The file it names is missed, so the scope narrows silently.
  - D9 asks for every literal `import()` and `require()` argument.
- **F2. LOW, design.** Location: `internal/typescriptimpact/tsconfig.go`, `readChain` (the `visited` check that returns an empty `compilerPaths`).
  - Take an `extends` list `[A, B]` where both extend one base that sets `paths`, and A overrides `paths`.
  - TypeScript gives B's view, the base's `paths`.
  - The second read of the base comes back empty, so A's `paths` stay in force. The mapping comes out wrong and the narrowing may be wrong.
  - Only a true cycle should read as empty.
- **F3. LOW, design.** Location: `internal/typescriptimpact/tsconfig.go`, `compilerPaths.mapping` (`filepath.Join(targetsDir, target)`).
  - A `paths` target that uses TypeScript's `${configDir}` substitution is joined literally, so it never resolves.
  - Every import through that alias drops out of the closure, and the scope narrows silently.
- **F4. LOW, design.** Location: `internal/typescriptimpact/lex.go`, `regexAllowed`, where any punctuation but `)`, `]` or `}` allows a regex.
  - In `.tsx`, the `/` of a closing tag `</p>` follows `<`, so `skipRegex` swallows text up to the next `/` on the line.
  - Text after it on that line is then lexed out of phase. A backtick there can pair with a later template and hide the imports between them.
  - The documented bound covers only a "stray" backtick, not one this misreading creates.

No other function or branch the diff changes gave a wrong result, a swallowed error or an inconsistent state in the cases I ran.

Tool calls:
1. Read `closure` in `internal/importimpact/closure.go` and the Reader interface uses, to check how deleted targets reach the resolver. My context held `derive.go` but not `closure.go`.

I created no throwaway repositories.
