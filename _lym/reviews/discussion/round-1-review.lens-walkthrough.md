```yaml
lens: walkthrough
outcome: reported
```

walkthrough lens: each decision run end to end on one concrete case.

**Decisions walked**

- **D1, D2:** a fresh task worktree of an npm and vitest hub, `gate.build` set to `npx tsc --noEmit`, vitest tiers set to `shared_build: true`. **Purpose not met.** Nothing in the design makes the worktree's `node_modules` on this machine.
- **D3:** a vitest tier (`counter: vitest`, `results: junit`) run locally and sent to the farm. **Purpose met** for counting. The record's input is wrong about the booleans' home: `VSTest` is not on the wire.
- **D4:** a `none`-kind plan on the typescript row with a card at `src/a.ts#Foo`. **Purpose met.** It seeds by path, and the unit is the file.
- **D5:** moving `ParseMintedCSharpID` into the csharp plan kind's code. **Purpose partly met.** The function has three call sites, not "one caller". One of them is the generic `targetdirs.go` fallback.
- **D6:** a Python run after the move. uv-lock's `settings(root)` emits `UV_FIND_LINKS` for the per-kind directory, and the server removes `pythonwheels` at start. **Purpose met.**
- **D8, D9:** a change to `src/util.ts` that `src/util.test.ts` imports as `./util.js`. The `.js` ending resolves to `.ts`, the closure reaches the test, and a changed `package.json` or `tsconfig.json` goes Whole as a non-source path. **Purpose met.**
- **D10:** a bug fix that adds `src/fix.ts` and a test `src/fix.test.ts` that imports it. On the base checkout the import fails to load. **Purpose at risk.** The verdict for that case rests on an unobserved vitest recording, and the stated fallback judges it unjudged.
- **D11:** the farm request for a vitest tier. Through D3's entry, the gate word becomes `--reporter=default --reporter=junit --outputFile.junit="$JUNIT_FILE"`. **Purpose met.**
- **D12:** node installed by nvm at `~/.nvm/versions/node/v22.x/bin/node`. The root is two levels up and has the tarball layout. Only the kept files are sent. On the farm, `bin/npm`'s `env node` shebang resolves, because the run's `PATH` puts the toolchain's directories first (`internal/farmserve/runner.go:29`, `:160`). **Purpose met.**
- **D13, D14:** the lock entry `node_modules/@esbuild/linux-x64`. The hub forms a `farmwire.Dependency`, and the farm's layout must map it to `_cacache/content-v2/sha512/<hex>`. **Purpose not met as designed.** The `Dependency` the hub hands over carries no integrity, so the farm cannot compute the content path.
- **D15:** the glyph `src/a.ts#Foo.bar`, whose unit is a file path. **Purpose met**, given the tag.
- **D16, D17:** nothing to execute.

**Findings**

1. **MEDIUM, design.** Location: `_lym/discussion/decision-record.md` D2 (lines 48–66), D17 (lines 279–286).
   No decision makes a task worktree's `node_modules` on this machine, so a fresh worktree's vitest tiers and `gate.build` cannot run.
   - Walk: the new worktree holds no `node_modules`, because it is gitignored. `npx tsc --noEmit` then finds no local `typescript`: it either fetches the unrelated npm package `tsc` or fails, and `npx vitest run` fails the same way.
   - The Python model makes its `.venv` in `gate.build` (`docs/python-hub.md:42`). The TypeScript record's `gate.build` is only the type check.
   - Putting `npm ci` into `gate.build` would make the farm run it as the run's first command, with scripts on (`internal/gatecli/farmattempt.go`, the build `TierCommand` sent first). That breaks D14's bound that install scripts never run on the farm.
   - The record should decide how a worktree's `node_modules` is made locally, and how that step stays out of the farm's build.

2. **MEDIUM, design.** Location: D13 and D14 (record lines 227–261).
   The farm cannot place or find an npm tarball by digest from the `farmwire.Dependency` the hub sends.
   - `Dependency` holds only `Name`, `Version`, `MetadataOnly` and `Language` (`internal/farmwire/dependency.go:32-42`).
   - A kind's layout maps a dependency to its files through `heldFiles(dep)` alone (`internal/farmwire/dependency.go:57-60`). Both `lackingDependencies` and `markHeldDependenciesUsed` read that mapping (`internal/farmserve/language.go:265`).
   - D14's path, `_cacache/content-v2/sha512/<hex>`, comes from the lock's integrity, which no step hands to the layout.
   - uv-lock folds its extra fact into `Version` through `WheelVersion` (`internal/farmlisten/uvlock.go:177`). The record decides no such encoding for npm, and no wire change with a protocol bump either.

3. **MEDIUM, design.** Location: D10, judgement steps 2 and 3 and the paragraph after them (record lines 192–202).
   The most common TypeScript bug-fix shape can end unjudged instead of red.
   - Walk: on the base checkout, the changed test file's import of a module the fix adds fails to load. Step 2 calls it red only "when the file is recorded as failing to load". The record then says that if vitest records no testcase for it, "step 3 or step 1 judges the run", which means unjudged or failed.
   - Python counts the equivalent collection error as red (`internal/gatecli/redfirstpython.go`, `judgePythonRedFirst`, and `docs/python-hub.md` Red-first: "A named test's file that fails to import on the base counts red").
   - So the decision's purpose, judging a bug fix's tests on the base, rests on an unobserved vitest JUnit behaviour, and the fallback defeats it for this case.

4. **MEDIUM, consistency.** Location: D5, last bullet (record line 109).
   "`ParseMintedCSharpID` moves into the `csharp` plan kind's code, its one caller's side": the function has three call sites.
   - `internal/planparser/targetdirs.go:301` falls back to it for any glyph-language plan.
   - `internal/planglyph/resign.go:97` and `internal/planglyph/resign.go:132` call it.
   - The `targetdirs.go` fallback is a C# branch in language-neutral code. Moving the function does not remove that branch, and D5's constant scan cannot see it, because it references a function, not an alphabet constant.

5. **LOW, consistency.** Location: D3 (record line 83).
   "The farm wire carries the tier's results format by name in place of its `VSTest` and `JUnitResults` booleans": the wire holds only `JUnitResults` (`internal/farmwire/runmessages.go:128-130`).
   - `VSTest` and `JUnitResults` are fields of `farmcore.RunFacts` (`internal/farmcore/placement.go:68-73`).
   - `RunBar` branches on them (`internal/farmcore/placement.go:115-119`), and `internal/gatecli/farmroute.go:161-163` sets them from counter names.
   - The step that replaces the booleans meets a different structure from the one it names, and the record leaves undecided how those placement bars come from the counter declarations.

Tool calls:
1. Grepped `internal/farmserve` for how a run's `PATH` is formed, and `internal/farmlisten/uvlock.go` for how a `Dependency` is built. The context lacked whether `bin/npm`'s `env node` shebang resolves on the farm, and how a kind folds extra identity into a `Dependency`.

No throwaway repositories created.
