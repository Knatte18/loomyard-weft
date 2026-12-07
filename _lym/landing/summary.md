# Share the import closure in importimpact; add the node-dist toolchain

## What changes

Two pieces that a TypeScript row builds on, neither of which any row names yet beyond Python.

**The import closure is shared.**
The language-neutral part of `internal/pythonimpact` moves to `internal/importimpact` (new):

- the diff derivation (`DeriveDiff`, `DeriveChanges`) and the derivation from a plan's seeds (`DeriveSeeds`);
- the drop of the row's `tool_paths` and of inert paths;
- the closure from changed or seeded files, deleted and renamed-away paths included;
- test file selection by the row's `plan.test_files` name patterns;
- the whole fallbacks, among them a changed path that is not a source file of the row;
- the scan's skipped directories.

A language supplies an `importimpact.Reader[S]`:
the specifiers a file imports, how one resolves to files, which changed source files force a whole run,
which files select every test file below them, the test-side rule red-first keeps working-tree text for,
and its own path drops.

`internal/pythonimpact` keeps Python's reader (`pythonimpact.Reader`), its `.pyc` and `pyvenv.cfg` drops and `ChangedTests`.
`DeriveDiff` and `DeriveCards` now take the hub's row, which `gatecli` passes from `cfg.Language()`.
The python-checkout red-first kind reads the reader's `TestSide` in place of its own `isTestSide`.
`langtable.Row` gains `NamesTestFile`, the base-name half of `IsTestFile`, which `IsTestFile` now calls.

**The node-dist toolchain kind.**
`internal/langtable` declares `node-dist`, with an entry in `hubToolchains` and `serverToolchains`.

- Hub side (`internal/farmlisten/node.go`): `node --version` names the toolchain.
  The root is the directory two levels above the `node` program on PATH, resolved through its links.
  It must hold `bin/node`, `lib/node_modules/npm` and the tarball's top-level `LICENSE`.
  A root of `/usr` or `/usr/local`, a root lacking that layout, or a `node` that resolves to another name (a version manager's shim)
  fails the read, so the run stays local with a cause naming an official Node tarball, nvm or fnm as the way forward.
  The distribution sent holds `bin/node`, `bin/npm`, `bin/npx` and `lib/node_modules/npm` alone,
  its links resolved as every distribution's are.
- Farm side (`internal/farmserve/node.go`): the row's `program_path` and `version_pattern` locate it;
  the kind keeps no cache, home directory or settings of its own.

## Design decisions

- **pythonimpact's derivations take the row as an argument.**
  The shared closure reads the row's source extensions, tool paths and test-file names,
  and PATTERN-language-table bars a decision site from reading the shipped table itself.
  So the existing pythonimpact tests keep every case and every expectation unchanged,
  and only their three calls gain the shipped python row as an argument.
- **Test files are selected by the row's name patterns alone.**
  The python row's `dir_suffixes: [tests]` would make a `conftest.py` or helper under `tests/` a test file under `IsTestFile`.
  `NamesTestFile` reads base names only, so the Python derivation selects exactly what it did before.
- **The reader is generic over its specifier type.**
  Python's specifier is its `Import` (a module path, anchored or not); a TypeScript reader can carry its own.
- **`internal/importimpact` is not in the literal scan's exempt set.**
  It reads every file-name fact from the row and holds no row literal,
  and the scan's stale check refuses an exemption that matches nothing.
- **A shim is recognised by the name `node` resolves to.**
  A binary shim such as Volta's or mise's resolves to a program of another name.
  A shell-script shim such as asdf's or nodenv's sits in a directory without the tarball's layout, and the layout check refuses it.
- **Unverified risk for the npm-lock work:** `bin/npm` travels as a resolved copy of `lib/node_modules/npm/bin/npm-cli.js`, as specified.
  That script loads `../lib/cli.js` relative to its own path, so the copy at `bin/npm` may not find npm's code on the farm.
  The farm acceptance test of `npm ci` should show this. If it fails, that test is where the fix is decided:
  for example, `bin/npm` and `bin/npx` travel as links.

## Tests

- `internal/pythonimpact`'s existing derivation tests run on the shared core with unchanged cases and expectations.
- `internal/importimpact/derive_test.go` drives the shared core through a toy reader, over a row with two source extensions.
  It covers a forced whole run, the reader's file and directory drops, the row's tool paths, a file that selects below,
  and the name-only test selection.
- `internal/farmlisten/node_test.go`:
  - an official tarball layout gives its root, and its stream holds node, npm, npx and npm's package alone;
  - a root without npm's package, a root of `/usr` or `/usr/local`, and a shim each fail with a cause naming an official Node tarball.
- The kind registry tests of `farmlisten` and `farmserve` cover the new `node-dist` entries.

## Merge danger

**Door:** two-way
**Blast radius:** gate
