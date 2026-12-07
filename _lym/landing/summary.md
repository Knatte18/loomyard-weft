# Share the import closure and add the node-dist farm toolchain kind

This prepares TypeScript support with two pieces that no TypeScript row uses yet.

## Shared import closure

The language-neutral part of `internal/pythonimpact` moves to the new `internal/importimpact`:
the diff and seed derivations, the path drops, the tree scan, the import closure, test file selection and the whole-run fallbacks.
A language supplies an `importimpact.Reader`: its imports and how they resolve,
the changed files that force a whole run, the files that select every test below them, its test-side rule and its own path drops.
`internal/pythonimpact` keeps Python's reader and `ChangedTests`.
A later language does not have to write the closure, test file selection or whole-run fallbacks again.

Python's derivations are meant to be unchanged. What differs in the code:

- The derivations now read source extensions, tool output directories and test file names from the python row.
  `ChangedTests` keeps its own test file name rule in Go.
- The new `langtable.Row.NamesTestFile` matches on the base name alone, so a helper under `tests/` is not selected as a test file.
  `IsTestFile` is built on it and keeps its meaning.
- Red-first's test-side check moves from `gatecli` to the Python reader's `TestSide`.
- `DeriveDiff` and `DeriveCards` now take the language row.

`internal/importimpact` is not added to the literal scan's exempt set.
It holds no row literal, and an exempt entry that matches nothing fails the scan's stale check.

## node-dist toolchain kind

`langtable` declares `node-dist`, with its hub side in `internal/farmlisten` and its farm side in `internal/farmserve`.
No shipped row names it yet.

- The hub takes the distribution two levels above the resolved `node`, and its version from `node --version`.
- The run stays local for a root of `/usr` or `/usr/local`, a version manager's shim,
  or a root without `bin/node`, `lib/node_modules/npm` and `LICENSE`.
  The cause names an official Node tarball, nvm or fnm as the way forward.
- Only `bin/node`, `bin/npm`, `bin/npx` and `lib/node_modules/npm` are sent.
- The farm side keeps no cache or home directory and adds no run settings.

The layout check does not prove that `node` is self-contained.
A build with the same layout that links libraries the farm lacks fails on the farm instead of staying local.

## To check by hand

- `bin/npm` and `bin/npx` do not load on the farm as sent (`keptNodeDistEntries` in `internal/farmlisten/node.go`).
  Their symlinks travel resolved, so each script sits in `bin/`, away from the files it requires relative to npm's package.
  This is left for the change that first runs npm on a farm.
- Confirm that `internal/importimpact` belongs outside the literal scan's exempt set, for the reason given above.
- Confirm that `npm` is the right dependency program for node-dist (`dependencyProgram` in `internal/farmlisten/node.go`).
- The node-dist tests use a laid-out fixture, not a real Node distribution, and no farm run with Node was made.

## Merge danger

**Door:** two-way
**Blast radius:** gate
