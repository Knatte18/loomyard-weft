# Send a TypeScript hub's npm packages to its farm as npm-lock

The language table's `typescript` row now names the new `npm-lock` dependency kind, in place of `none`.
A farm run of a TypeScript hub so carries the registry tarballs its `package-lock.json` installs,
and the farm's offline `npm ci` takes them from an npm cache of the run's own.

## Hub side (`internal/farmlisten`, `internal/farmwire`)

- `npmlock.go` reads `package-lock.json` at the worktree root, `lockfileVersion` 2 or 3, through its `packages` map.
  It takes every entry installed below a `node_modules/` segment at any depth,
  such as `packages/halve/node_modules/lodash`.
  It skips the root entry, workspace packages, links and bundled (`inBundle`) entries.
  It also skips entries whose `os`, `cpu` or `libc` exclude the farm:
  Linux with glibc, on this machine's architecture as Node names it.
- Each taken entry needs an `https` `resolved` URL and a `sha512` integrity.
  `farmwire.NPMTarballVersion` folds the version and the hex SHA-512 into `Dependency.Version`,
  so the wire's shape is unchanged.
- The run stays local with a cause when the lock is absent, unparsable or of a version other than 2 or 3,
  or when an entry has no `https` source or no SHA-512.
- A tarball the farm lacks is fetched into `fetched/npm-lock` of the hub's fetch root and checked against its SHA-512.
  A 401 or 403 answer keeps the tier local, with a cause naming the lock entry and the registry's host.
- The wheel fetch and the tarball fetch now share `fetchFile` and `writeWhole`.
  `DependencySource` gains an optional `Client` for those fetches.

## Farm side (`internal/farmserve`)

- `npm-lock` keeps its tarballs in `deps/npm-lock` as an npm cache's content directory,
  at `_cacache/content-v2/sha512/<hex 0-2>/<hex 2-4>/<rest>`.
  The content file is its own held marker: `markUsed` sets its modification time,
  and trim evicts the least recently used tarball first.
- Server dependency kinds gain an optional `runPreparer.prepareRun(temp, cache)`.
  It runs before the run's first command and returns environment entries.
  npm-lock's creates `<temp>/npm-cache` with `_cacache/content-v2` linked to the shared directory
  and sets `npm_config_cache`.
  npm's index and temporary writes so stay in the run.
- The preparation is called from `runner.go`, where the run's temp directory is known.

## Tests and recordings

- The recorded lock in `testdata/npmlock/` locks a vitest 5.1.2 project with a workspace,
  and `sources.txt` names the npm and Node versions.
  `TestNPMLockContract` compares the package names a farm takes from a real npm's lock of that project
  with the recording's.
- vitest 5.1.2 reaches its platform binaries through `@rolldown/binding-*` and `lightningcss-*`,
  not esbuild and rollup, so `TestNPMLockTarballs` pins platform selection on those.
- The recording's `-musl` packages carry no `libc` field, so a glibc farm is sent them too.
- `TestNPMLockInstallsOfflineFromTheRunsOwnCache` pins that a real offline `npm ci` installs
  from a read-only content directory by digest, skips an absent foreign-platform optional package,
  and writes `node_modules/.package-lock.json`.

## To check by hand

- Both real-npm tests skip where `node` or `npm` is not on PATH.
  Run the tier1 tests of `internal/farmlisten` and `internal/farmserve` with Node 20 or later on PATH.
- The command in `testdata/npmlock/sources.txt` lacks the `--offline` that `-record-npm-lock` writes,
  so the current `TestNPMLockContract` did not produce that line.
- The recorded lock in `internal/farmlisten/testdata/npmlock/` is held to real npm by package name alone,
  since npm resolves a range to whatever its cache holds. A version drift goes unnoticed.
- `TestNPMLockTarballs` in `internal/farmlisten/npmlock_test.go` covers no esbuild or rollup entry,
  since the recording holds neither.

## Merge danger

**Door:** two-way
**Blast radius:** farm
