# Send node-dist's bin/npm and bin/npx as scripts that run npm's files

The node-dist toolchain kind sent `bin/npm` and `bin/npx` as resolved copies of `lib/node_modules/npm/bin/npm-cli.js` and `npx-cli.js`.
Node resolves those files' `require('../lib/cli.js')` from the file's own path,
so a copy in `bin` fails on the farm with `Cannot find module '../lib/cli.js'`.
The npm-lock dependency kind runs `npm ci` on the farm, so both programs must work there.

## What changes

- A hub toolchain kind now names `writtenPrograms`: executable scripts the hub writes into the distribution, keyed by slash path.
  `writeToolchainRoot` leaves the distribution's own entry at each such path out of the stream,
  and writes each script after the tree and the carried files as a regular file of mode 0755.
  The Go, .NET and uv-python kinds write none.
- node-dist no longer keeps `bin/npm` and `bin/npx`.
  It writes each as a POSIX shell script that runs `exec "$bin/node" "$bin/../lib/node_modules/npm/bin/<cli>.js" "$@"`,
  where `bin` is the script's own directory taken from `$0` by parameter expansion,
  so the script needs no other program on `PATH`.
- `internal/farmlisten`'s package doc and `docs/languages.md` describe the new share of the distribution.

## Design decisions

- Scripts rather than links.
  The other way was to let the toolchain stream carry links that stay inside the root.
  That changes `writeToolchainRoot`'s contract of regular files and directories alone, and the farm's extract would have to accept a link entry in a toolchain stream.
  A written script keeps both ends as they are.
- The written programs replace the kind's kept entries in `writeToolchainRoot` itself,
  so no kind can send the same path twice.

## Tests

- `TestWriteToolchainRoot`'s node-dist case pins the stream: `bin/node` and npm's package from the tree, then `bin/npm` and `bin/npx` as the two scripts.
- `TestNodeDistNpmProgramsRunNpmsFilesWithTheNodeBesideThem` (Linux, spawns a shell) unpacks the stream with each entry's mode,
  puts a stand-in `node` that prints its arguments in `bin`, and runs `bin/npm` and `bin/npx` with an empty environment.
  Each passes npm's own file in the unpacked package and every argument, a spaced one included, to that `node`.
- The fix against a real npm is proven by the npm-lock dependency kind's real-npm acceptance test, which runs `npm ci` on a farm.

## Merge danger

**Door:** two-way
**Blast radius:** farmlisten

No shipped language row names node-dist, so no farm holds a node-dist distribution sent with the old copies.
A farm that did would keep it, since a farm is sent a distribution only when it lacks that version.
