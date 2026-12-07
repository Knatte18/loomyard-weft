# Send a TypeScript hub's npm packages to its farm as npm-lock

The language table's `typescript` row now names the new `npm-lock` dependency kind, in place of `none`.
A farm run of a TypeScript hub so carries the registry tarballs its `package-lock.json` installs,
and the farm's offline `npm ci` takes them from an npm cache of the run's own.

## Hub side (`internal/farmlisten`, `internal/farmwire`)

- `npmlock.go` reads `package-lock.json` at the worktree root, `lockfileVersion` 2 or 3, through its `packages` map.
  It takes every entry installed below a `node_modules/` segment at any depth, such as `packages/halve/node_modules/lodash`.
  It skips the root entry, workspace packages (no `node_modules/` segment), `link: true` and `inBundle` entries.
  It also skips entries whose `os`, `cpu` or `libc` exclude the farm: Linux, glibc, and this machine's architecture as Node names it (`x64`, `arm64`).
  The platform check follows npm's own rule, with `!` names and `any`.
- Each taken entry needs an `https` `resolved` URL and a `sha512` integrity.
  `farmwire.NPMTarballVersion` folds the version and the hex SHA-512 into `Dependency.Version`, so the wire's shape is unchanged.
- The run stays local with a cause naming the entry when the lock is absent or of version 1,
  when an entry comes from git, a file or any other non-https source, or when it has no SHA-512.
- A tarball the farm lacks is fetched into `fetched/npm-lock` of the hub's fetch root and checked against its SHA-512.
  A 401 or 403 answer fails the send with a cause naming the lock entry and the registry's host, so the tier runs locally.
- The wheel fetch and the tarball fetch now share `fetchFile` and `writeWhole`, which take the digest algorithm.
  `DependencySource` gained an optional `Client` for those fetches, which defaults to `http.DefaultClient`.
- The recorded lock in `testdata/npmlock/` comes from real npm 10.9.9 under Node v22.23.5.
  It locks a vitest 5.1.2 project with a workspace whose own `lodash` 3.10.1 is nested.
  Its `README.md` names how it was made.

## Farm side (`internal/farmserve`)

- `npm-lock` keeps its tarballs in `deps/npm-lock` as an npm cache's content directory:
  `_cacache/content-v2/sha512/<hex 0-2>/<hex 2-4>/<rest>`.
  That is the path cacache reads by digest whenever the lock gives a package's integrity and URL.
  The content file is its own held marker, so `markUsed` sets its modification time and trim evicts the least recently used tarball first.
- Server dependency kinds gain an optional run-preparation method, `runPreparer.prepareRun(temp, cache)`, beside `usageMarker`.
  It runs before the run's first command and returns environment entries.
  npm-lock's creates `<temp>/npm-cache/_cacache` with `content-v2` linked to the shared content directory and returns `npm_config_cache=<temp>/npm-cache`.
  npm's index, temporary and `_npx` writes so stay in the run, and the shared tarballs are only read.
  Its `settings` returns none, since `settings` gets the RAM root alone.

## Verified npm behaviour

`TestNPMLockInstallsOfflineFromTheRunsOwnCache` runs real npm.
It packs three local packages and builds a version 3 lock whose URLs name an unreachable registry.
It lays two tarballs through the npm-lock server kind into a shared content directory and makes that directory read-only.
It then runs the documented build's guarded `npm ci --ignore-scripts` with the row's run settings and the prepared per-run cache.
Under Node v22.23.5 and npm 10.9.9 it passes:

- `npm ci --offline` installs from the content directory by digest alone, with no registry metadata.
- npm skips the lock's foreign-platform optional entry, whose tarball the cache lacks.
- npm writes `node_modules/.package-lock.json`, no older than `package.json` and the lock.
- The documented build, run again over the same lock, keeps `node_modules`.

The test skips when `node` or `npm` is not on PATH, as the repository's vitest JUnit recording test does.

## Design decisions

- vitest 5.1.2 builds on rolldown and lightningcss, not esbuild and rollup.
  The hub test therefore pins that farm platform's `@rolldown/binding-*` and `lightningcss-*` packages.
- npm 10.9.9 writes no `libc` field into the lock for these packages, so a glibc farm takes the `-musl` packages of its architecture too.
  This follows the stated fallback for platform fields a real lock lacks: such packages are sent, not skipped.
- The run-preparation method is called from the runner's run setup in `runner.go`, beside the language settings.
  That is where the run's temp directory is created; `runsession.go` never sees it.
- npm-lock ignores the toolchain reader, since nothing in its selection depends on the toolchain version.
  A TypeScript language a hub's farm runs beside another hub language therefore sends its tarballs too.
- `PATTERN-sole-parsers` lists `readLockedTarballs` as the sole parser of a worktree's `package-lock.json`.
  The literal scan exempts `internal/farmlisten/npmlock.go` as the kind's code.

## Merge danger

**Door:** two-way
**Blast radius:** farm
