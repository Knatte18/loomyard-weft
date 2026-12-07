```yaml
lens: walkthrough
outcome: reported
```

**Lens: walkthrough.** I walked each decision through one concrete case.

**Decision walks:**
- **D1/D2**, a fresh TypeScript worktree, local gate call:
  1. The shared build runs `npm ci --ignore-scripts && npx tsc --noEmit`.
  2. That creates `node_modules`.
  3. The vitest tiers run against it.

  Purpose met.
- **D2/D14**, the same call on the farm:
  1. The farm runner applies the row's `run_settings` to every build and command (`internal/farmserve/runner.go:152`, `internal/farmserve/language.go:138`).
  2. The run-preparation seam has both inputs it needs, because the runner holds the run's `temp` and `root` at `runner.go:127` and `:151`.
  3. The build runs offline from the per-run cache.
  4. On a second tier of the same gate call, the kept tree is reused and the build is skipped (`internal/farmserve/runsession.go:135-138`). The kept tree is keyed per gate call (`internal/farmwire/runmessages.go:123`).
  5. `copyTree` keeps the `.bin` symlinks (`internal/farmserve/buildstore.go:127`).

  Purpose met, subject to F1's unobserved facts.
- **D3**, a narrowed vitest tier on the farm:
  1. The JUnit word is rendered through `$LYM_JUNIT_FILE`. Today the code hard-codes pytest's word there (`internal/gatecli/farmattempt.go:296`).
  2. The declared "one invocation per results file" fact keeps a run of more than one invocation local, replacing `JUnitResults && Invocations > 1` (`internal/farmcore/placement.go:119`).

  Purpose met.
- **D4**, a plan in language `typescript`:
  1. The plan's kind comes from the row's kind, which is `none`.
  2. The hub row's kind is also `none`, so seeding goes by path.
  3. The card paths and the glyph units become file seeds.
  4. The closure runs from those seeds.

  Purpose met (`internal/planparser/plankind.go:24`, `internal/planparser/glyphref.go:59`).
- **D5**, `ParseMintedCSharpID`: walked in three places, the failuretrace member, `TargetHolds`, and the csharp re-sign code. The end state misses the purpose; see finding 1.
- **D6**, uv-lock's `settings(root)` setting `UV_FIND_LINKS` from the kind's subdirectory: `root` is passed in, so the path can be computed. Purpose met. I did not walk the `linkSharedCaches` remark: my tool calls ran out before I could read `internal/farmserve/ramroot.go:106` past its signature.
- **D8/D9**, a change to `src/a.ts` imported as `./a.js` from `src/a.test.ts`:
  1. The specifier is read.
  2. `.js` resolves onto `.ts`.
  3. The closure reaches the test file, which the suffix marks as a test.
  4. A changed `package.json` is not a source file, so D8's shared rule runs the call Whole, as the criterion expects.

  Purpose met.
- **D10**, a red-first check where the base lacks a fixed function:
  1. The base is checked out with the worktree's `node_modules` linked in.
  2. No build runs, because the row's `red_first_shared_build` is false.
  3. The tier runs and its classnames are joined to `dir`.
  4. A failing testcase reads red.

  Purpose met within the stated bounds.
- **D11**, a narrowed share that no `include` glob matches: `--passWithNoTests` makes it pass with zero tests. Purpose met, but D3's entry contract has no duty for this word; see finding 2.
- **D12**, an nvm root:
  1. `node --version` passes the pattern.
  2. The root is two levels up and holds the layout.
  3. `bin/node`, the `bin/npm` and `bin/npx` symlinks, and npm's package are sent.
  4. On the farm, PATH holds `bin`, so the `#!/usr/bin/env node` shebang resolves.

  Purpose met.
- **D13 to D14**, a nested `packages/a/node_modules/@esbuild/linux-x64` entry:
  1. The key holds a `node_modules/` segment.
  2. The platform filter matches the farm.
  3. `Version` folds the version and the hex digest.
  4. `heldFiles` builds `_cacache/content-v2/sha512/xx/yy/rest` under the kind's directory.
  5. `receiveDependencies` stores it in `lang.dependencyCache(root)` (`runsession.go:194`).
  6. The run's cache link points at `<kind dir>/_cacache/content-v2`, so the held path and the link agree.

  Purpose met, subject to F1.
- **D15/D16/D17**: no mechanism to walk beyond the alphabet entry, the lens file and the docs.

**Findings:**

1. **LOW, design, `_lym/discussion/decision-record.md:123`.** D5 puts the `targetdirs.go` minted-id fallback behind the csharp plan kind, which leaves it dead code.
   - **Why:** `TargetHolds` reaches the fallback only when `ParseRef(plan, member)` fails (`internal/planparser/targetdirs.go:299-302`). On a csharp-kind plan, `ParseRef` already parses in the C# alphabet (`glyphref.go:39`, `:59-62`), so the fallback never runs there.
   - **Effect:** the only plans that used it, a non-C# plan whose failuretrace member is a C# id quarry minted (`internal/failuretrace/trace.go:109`), lose it silently. The decision's mechanism yields a dead seam, not the moved behaviour.
   - **Fix:** either drop the fallback and state that change, or key the minted-id parse on the member's own alphabet, found from the answered file's row through `alphabetCodes`, not on the plan kind.
   - **Related:** D5's other half, "the `resign.go` callers reach it through the csharp plan kind's re-sign code", walks onto `alphabetCodes`' C# entry (`internal/planglyph/alphabet.go:62-68`, `resign.go:97`, `:132`). That is alphabet-keyed code in planglyph, not a plan kind, so the record names the wrong owner.
2. **LOW, consistency, `_lym/discussion/decision-record.md:81-86` and `:266-269`.** D3's counter-registry entry lists four duties: build the counter, write the results word, refuse conflicting words, read results. D11 needs a fifth: a word added to narrowed invocations only (`--passWithNoTests`). No duty in the D3 contract carries it, so an implementer following D3 would add a vitest-specific branch in the narrowing code, the kind of branch D3 exists to remove. The fix adds the narrowed-invocation word to D3's entry duties.

Under the incremental rule, both are new findings below BLOCKING. Both sit on changed hunks: D5 was rewritten for F7, and D11 for F11.

No throwaway repositories were created.

**Tool calls:**
1. `{temp}`/`{root}` placeholders and the farm's run-settings code: to check that D14's seam and D2's `run_settings` get their inputs.
2. `internal/farmserve/runner.go:125-185` and the JUnit-word sites: to walk the farm build's environment and the vitest word.
3. Plan kind against glyph alphabet in planparser and langtable: to walk D4 for a TypeScript plan.
4. References to quarry alphabet constants, the `alphabetCodes` table and `glyphref.go`: to walk D5's scan and its owner.
5. `git log` on the `targetdirs.go` fallback and the callers of `TargetHolds`: to find which plans reach the fallback.
6. `linkSharedCaches`: for D6's shared-cache remark. It returned only the signature and callers, so that walk is unresolved.
