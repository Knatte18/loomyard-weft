```yaml
lens: code-correctness
outcome: reported
```

code-correctness lens: I ran the changed functions and branches step by step on concrete inputs.

**Per function or branch: the case I ran, and the result**

- `importimpact.DeriveDiff`
  - Empty base returns Whole "no base commit to diff from". Correct.
  - A cancelled ctx returns the ctx error. Correct.
  - A base that is not an ancestor returns Whole. Correct.
  - A failed `ChangedPaths` with a live ctx returns Whole "read failed"; with a cancelled ctx it returns the error. Correct, and the same as the removed code.
- `importimpact.DeriveChanges`
  - `changed=nil` returns the empty Scope. Correct.
  - `["app/x.pyc"]` is dropped by `DropsFile`. Correct.
  - `["a/.venv/x.py"]` is dropped by `ToolPaths`. Correct.
  - A path under a directory holding `pyvenv.cfg` is dropped by `DropsDir`, which is handed `worktree/a` as an absolute path. Correct.
  - `["pyproject.toml"]` returns Whole "pyproject.toml is neither inert nor a .py file". The message is byte-identical to the old one. Correct.
  - `.py` outside dir returns Whole "lies outside". Correct.
  - A failed scan returns Whole. Correct.
  - Check order: tool output, then inert, then extension, then ForcesWhole, then dir. This is the old order, with ForcesWhole added. Correct.
- `importimpact.isToolOutput`
  - A one-part path such as `"x.py"` gives an empty `parts[:0]` loop, so the result is `DropsFile` only. Correct.
  - A deep path walks every ancestor prefix. Correct.
- `importimpact.seedFile`: a forcing file outside dir reports "forces a whole run" rather than "lies outside". Both are Whole, and Python never forces. Correct.
- `importimpact.DeriveSeeds`
  - All seeds inert gives the empty Scope. Correct.
  - A seed with no File and no Name gives Whole "names neither a file nor a module", the same as the old text. Correct.
  - A name that resolves to nothing passes the resolver's reason through. Correct.
  - `dir` is cleaned twice (once by `DeriveCards`, once here). That is harmless. Correct.
- `importimpact.closure`
  - A deleted seed `conftest.py` absent from sources gets `reached` set and `SelectsBelow` true, so it selects the tests below it, as the old `closure[path.Join(dir, ConftestName)]` did. Correct.
  - A root `conftest.py` sets `selectingDirs["."]`, which `underSelectingDir` reaches at `dir == "."`. Correct.
  - No test selected gives `NoTestFile`. Correct.
- `langtable.Row.IsTestFile` and `NamesTestFile`
  - For the python row on `tests/conftest.py`: `NamesTestFile` is false, the extension is a source extension, and the dir suffix `tests` matches, so the result is true. That matches the old result.
  - For `test_x.py`, both are true.
  - For `x_test.py`, the suffix matches.
  - A row with no patterns gives `IsTestFile` true and `NamesTestFile` false.
  - In the closure, the python row's `NamesTestFile` equals the old `isTestFile`. Correct.
- `pythonimpact.Reader`: each method is a moved body (`TestSide` is the old `isTestSide`, `filesOf` and `newModuleIndex` are unchanged). Correct.
- `pythonimpact.DeriveCards`: the module index is rebuilt per module name instead of once. Results are equal, and the cost is performance only. Correct.
- gatecli `keepHeadTestSide`: `(pythonimpact.Reader{}).TestSide(row, rel)` gives the same results as the removed `isTestSide`. Correct.
- farmlisten `nodeDistToolchain.callerToolchain`
  - node missing from PATH: `LookPath` fails, and the error names the way forward. Correct.
  - A dangling link: `EvalSymlinks` fails, and the error carries no way forward. That is minor and consistent with the other kinds.
  - `--version` prints `"v20.11.1\n"`, which is trimmed. Correct.
- farmlisten `nodeDistRoot`
  - `/usr/bin/node` is caught as a system root. Correct.
  - A Volta link to `volta-shim` is caught as a shim. Correct.
  - asdf's shell shim at `~/.asdf/shims/node` has root `~/.asdf`, which lacks `bin/node`, so the layout check refuses it. Correct.
  - fnm's multishell symlink resolves to the install. Correct.
  - Debian's `/usr/bin/node` resolves through `/etc/alternatives/node` to `/usr/bin/nodejs`. It is refused by the shim check with the wrong cause: **finding 3**.
- farmlisten `keepsDistributionEntry`
  - `"bin"`, `"lib"` and `"lib/node_modules"` are kept as ancestors.
  - `"lib/node_modules/npmx"` and `"bin/corepack"` are refused.
  - `"lib/node_modules/npm/bin/npm-cli.js"` is kept as a descendant.
  - All correct.
- `bin/npm` and `bin/npx` traced through `writeTree`: `os.Stat` follows the link, so the content of `npm-cli.js` travels as a regular file named `bin/npm`. That breaks npm on the farm: **finding 1**.
- farmlisten `dependencyProgram`: it returns `""`, which `DependencySource.run` turns into a program named after the language, not npm: **finding 2**.
- farmserve `nodeDistToolchain`: every method returns nil or empty. The run's PATH already holds `filepath.Dir(binary)`, which is the distribution's `bin`, so a `#!/usr/bin/env node` script finds node. Correct.

**Findings**

1. **MEDIUM, design.** `internal/farmlisten/node.go:211-214` (`keptNodeDistEntries`, with links resolved by `writeTree`). The `bin/npm` and `bin/npx` sent to a farm are copies of `npm-cli.js` and `npx-cli.js` placed in `bin/`. These scripts load `require('../lib/cli.js')` relative to their own path. On the farm that resolves to `<root>/lib/cli.js`, which does not exist. The code is at `<root>/lib/node_modules/npm/lib/cli.js`. So `npm` and `npx` fail on every farm this kind provisions.
   - Evidence: `internal/farmlisten/provision.go:236-240` (`os.Stat` follows the link and `writeEntry` writes the target's content under the link's name), and the change description's own "Unverified risk" note.
   - Node resolves a main script's relative require from its real path. A link works for that reason; a copy has no link to follow.
   - Fix direction: send `bin/npm` and `bin/npx` as entries that reach npm's package at run time, or have the farm call `node lib/node_modules/npm/bin/npm-cli.js`. Either choice departs from D12's "travel as uv-python's symlinks do", so it is the parent's to settle.
2. **MEDIUM, design.** `internal/farmlisten/node.go:288-291` (`dependencyProgram`). The doc comment says "the npm program on PATH", but the method returns `""`. `DependencySource.run` (`internal/farmlisten/dependencies.go:462-465`) replaces an empty program with `string(s.Language)`, the row's language name, such as `typescript`. A future npm-lock kind reached through `farmlisten.DependencyProgram` (caller: `internal/gatecli/farmattempt.go:173`) would therefore spawn a program named after the language, not npm. The empty result only works for dotnet, whose language name is its program's name. Fix: return `"npm"`.
3. **LOW, design.** `internal/farmlisten/node.go:258-263` (`nodeDistRoot`). The shim check runs before the system-root check. On Debian or Ubuntu, `/usr/bin/node` resolves through `/etc/alternatives/node` to `/usr/bin/nodejs`, whose base name differs from `node`. A system node is therefore reported as "a version manager's shim rather than node itself" instead of "where a system package installs node". The run still stays local with the right way forward, so only the cause is wrong. Fix: compute the root and test the system roots before the base-name shim test.

No throwaway repositories were created.

Tool calls:
1. `internal/farmlisten/provision.go:180-260` (`writeToolchainRoot`, `writeTree`, `writeEntry`), to trace how kept entries and links are written. My context held only the diff's doc-comment hunk.
2. A grep for `PATH=` in farmserve, to find where a farm run's PATH is built. Not in the manifest.
3. `internal/farmserve/runner.go:135-162`, to confirm the toolchain's `bin` directory is on the run's PATH, so npm's `#!/usr/bin/env node` resolves.
