```yaml
lens: walkthrough
outcome: reported
```

Task: walk each decision's mechanism end to end, and report any step whose input differs from what the step before produces, or any end state that misses the decision's purpose.

**Findings**

1. **MEDIUM — D14 with D2: the order of the install step and the shared build on the farm is unstated.**
   - Case: a vitest tier with `shared_build: true` and `gate.build: npx tsc --noEmit`, sent to the farm.
   - `docs/gate-farm.md` (around line 245) says the call's first such run "runs the hub's build first, and the farm keeps the tree a passing build left".
   - D14 places `npm ci` "before its first command". If the hub build is not one of the run's commands, `tsc` runs with no `node_modules` and fails. Every TypeScript farm call would then fail.
   - Later runs reuse the kept tree, and their own `npm ci` wipes and reinstalls `node_modules`. That costs time and is not stated.
   - Fix: say the install step runs before the shared build. Also say whether a run on a kept tree installs again.

2. **MEDIUM — D14 and D6: the run may not be able to write the shared npm cache, and the test does not cover it.**
   - Farm runs execute under the runner's namespace, which remounts with read-only and owned-copy mounts (`internal/farmserve/launch.go`, `namespace_linux.go`).
   - D14 points `npm_config_cache` at the shared `{dependencies}` directory. npm can create `_cacache/tmp` or other files there even on a by-digest read.
   - D14's acceptance test lays the cache and runs `npm ci` with no network, but not under the farm runner's mounts. A failure from a read-only cache would only show on a real farm.
   - Fix: run the D14 test through the farm runner, or say the cache directory is writable to runs and pin it.

3. **MEDIUM — D9: the Whole guard misses an inherited `paths` setting, so a narrowed call can miss tests.**
   - Case: the tier dir's `tsconfig.json` holds `"extends": "../../tsconfig.base.json"`, or a package such as `@tsconfig/...`, and that base sets `paths: {"@/*": ["src/*"]}`.
   - D9 checks only the `tsconfig*.json` files in the tier's `dir` for `paths` or `baseUrl`, so this tree is not sent Whole.
   - A test imports `@/cart`. That is a bare specifier, so it adds no edge, and a change to `src/cart.ts` selects no test. The narrowed call passes without running the test that reaches the change.
   - Fix: follow `extends`, or go Whole on any `extends` the reader does not resolve.
   - Related: Next.js and similar templates set `paths` by default, so such hubs always run Whole. The narrowing D9 promises misses a common setup. The record states no bound for this.

4. **MEDIUM — D10 and D11: the record does not say which root the file paths in the JUnit file are relative to.**
   - Case: a tier with `dir: web/` whose vitest config sits in `web/`.
   - D11 says the JUnit `classname` is "the file's relative path". Per the vitest docs that is relative to vitest's root, here `web/`, so the file reads as `src/a.test.ts`.
   - D10 matches failing testcases to "the changed files", which come from the diff as worktree-relative paths like `web/src/a.test.ts`.
   - Without a join of the tier dir or vitest root, no testcase of a changed file matches. The result reads as unjudged, or as red only through the exit-code rule.
   - Fix: state that classnames resolve against the tier's `dir`. The plan writer then also has to handle a vitest `root` setting that differs from it.

5. **LOW — D6 adds a second way to point a run at its dependency cache.**
   - `internal/farmserve/doc.go:158` says "The dependency kind owns the dependency cache, the settings that point a run at it". `uvLockDependencies.settings` already exists.
   - D6's `{dependencies}` row placeholder and D14's `npm_config_cache={dependencies}` duplicate that seam. Two mechanisms then point a run at the same directory and can drift apart.
   - Fix: either let the kind's own settings set `UV_FIND_LINKS` and `npm_config_cache`, or say why the placeholder is better and retire the old route.

6. **LOW — D15 and the D4 acceptance criterion: part of D4's test cannot run before the quarry tag.**
   - The D4 criterion seeds a `none`-kind plan "on the `typescript` row from a card's … glyph targets". That needs the row's `glyph_alphabet` and the `alphabetCodes` entry.
   - D15 holds both until quarry v0.6.0 is tagged, so before the tag only the path-target half of the D4 test can run.
   - Fix: split that criterion between the parts before and after the tag.

7. **LOW — D5: the hint can name more than one row.**
   - Case: a go plan with the entry `Foo.Bar#Baz`.
   - The Go alphabet rejects it. Both the C# and Python alphabets may accept it, since Python units are dotted modules.
   - "names whichever row's alphabet parses the entry" does not say what the hint does when several rows parse it.

8. **LOW — D8: some of Python's path drops are not covered by `tool_paths`.**
   - `pythonimpact` drops `.pyc` files and any directory holding `pyvenv.cfg`, beyond `.venv`, `__pycache__` and `.pytest_cache`.
   - D8 moves "the drop of the row's `tool_paths`" to the core but does not say these two rules stay in Python's reader. The acceptance test of unchanged Python results would catch a slip, so this is low.

**Per decision: the case walked and the result**

| Decision | Case | Result |
|---|---|---|
| D1 | npm, vitest, one root `package-lock.json` | met |
| D2 | the row parses; literal scan run over `".ts"`, `"package.json"`, `"tsconfig.json"`, `"package-lock.json"` | no collision in production Go; met. `ToolPaths` has no production reader today (relevant to D8) |
| D3 | tier `counter: vitest, results: junit, command: npx vitest run {targets} {args}` | validated from the declarations, the registry word goes at the front of `{args}`, and the farm reads results through the wire's format field; met |
| D4 | `none` plan on the typescript row, card glyph `src/cart.ts#Cart.add` | the unit is a source file, so the file is seeded and the closure is derived; met, apart from finding 6 |
| D5 | go plan with a C# entry | met, apart from finding 7 |
| D6 | uv-lock run through `{dependencies}` | works, but with two mechanisms (finding 5) |
| D7 | prose rewrite | review only; met |
| D8 | Python diff on the shared core | met, apart from finding 8 |
| D9 | an inherited `paths` alias | broken (finding 3) |
| D10 | tier with `dir: web/` | broken (finding 4) |
| D11 | a failing vitest run | counts are read from JUnit; met |
| D12 | an nvm install | `~/.nvm/versions/node/vX/bin/node` gives a root holding `lib/node_modules/npm`; met. A Volta shim resolves to the wrong root and stays local, as the bound says |
| D13 | an esbuild platform entry on x64 | met |
| D14 | farm run with shared build | broken (findings 1 and 2) |
| D15 | sequencing around the tag | met, apart from finding 6 |
| D16, D17 | — | met |

**Tool calls**
- Grepped production Go for the row's file-name literals and for `ToolPaths` readers, to check D2 against the literal scan and D8's `tool_paths` drop.
- Grepped the farm packages for tree exclusion of untracked tool directories (no hits), to see whether `node_modules` travels.
- Read the tree, build and dependency lines of `docs/gate-farm.md`, for how the farm tree is sent and when the shared build runs (findings 1 and 2).
- Read the function outline of `internal/farmserve/python.go` and grepped for read-only mounts, for how a kind's cache directory and settings are exposed (findings 2 and 5).
- Grepped for owned-copy and read-only mounts and the dependency lines of `internal/farmserve/doc.go`, for whether runs see the cache read-only and who owns a run's cache settings (findings 2 and 5).
