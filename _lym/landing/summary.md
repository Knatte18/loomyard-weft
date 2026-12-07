# Make npm and npx run from a node-dist toolchain on a farm

The `node-dist` farm toolchain sent `bin/npm` and `bin/npx` as resolved copies of npm's `npm-cli.js` and `npx-cli.js`.
Those files find the rest of npm from their own path, so a copy in `bin` fails with `Cannot find module '../lib/cli.js'`.

The hub now writes `bin/npm` and `bin/npx` into the toolchain stream as shell scripts.
Each runs the distribution's own `bin/node` on the matching file in `lib/node_modules/npm/bin`.

## Design decisions

- The scripts replace the resolved copies; the tarball's own links are not sent.
  The toolchain stream stays regular files and directories only, and `farmserve`'s extraction is unchanged.
- `hubToolchain` gains `writtenPrograms()`, the programs the hub writes in place of a distribution's own entries.
  `writeToolchainRoot` leaves those paths out of the tree it walks and appends the written files with mode 0755.
  Only `node-dist` returns any.
- Each script locates `bin` from `$0` by parameter expansion, so it needs `/bin/sh` and no program on `PATH`.

## To check by hand

- No real npm was run from an unpacked distribution or on a farm.
  The new test runs both scripts with a stand-in `node` that prints its arguments.
- The hub sends a toolchain only when the farm lacks it.
  A farm that already holds the same Node version from before this change would keep the broken copies.
  No shipped language row names `node-dist` yet, so only a farm provisioned through a row that names it could hold them.
- The commit that fixes the `npm` and `npx` failure carries no `Root-Cause:` trailer.
  An empty commit after it holds the trailer.

## Merge danger

**Door:** two-way
**Blast radius:** farmlisten
