# lymnet: move the network layer into its own Go module

`lymnet/` is a new Go module for what machines working together need,
so that the compiler keeps that code apart from the CLI's internal packages.
`internal/farmcore`, `internal/lymrelease` and `internal/peerengine` move there,
and `internal/testkit/releasekit` moves to `lymnet/testkit/netkit`.
The farm server, listener, wire protocol and `lym peer` command stay under `internal/`.
Exported APIs carry over with two changes:
the `UserDirs` functions of `lymrelease` and `peerengine` now take the per-user state directory,
and an install needs the new `lymrelease.Machine.TempDir`.

`lym gate test` now covers the new module:

- A call with no target and every whole tier run also run `./...` in each nested module,
  for a tier whose command takes targets.
  A nested module is one that the `go.mod` of the tier's module replaces with a directory inside it
  that holds its own `go.mod`.
- `lym gate test ./lymnet/<pkg>` runs that package inside its module.
- The impacted set, the importers' vet run, the red-first run and the green-base record work across both modules.
- A farm run sends the dependencies of each module's `go.sum`.
- The repository-wide scans, the tier lint and the file-length ratchet cover `lymnet/`.

The PATTERN entries follow, `PATTERN-file-length` and `PATTERN-test-speed` in `PATTERN.md` among them,
along with the background files under `pattern/`.

## Design decisions

- **Module path.** The module is `github.com/Knatte18/lymnet`, outside the root module's path.
  A path under it would let the module import the root's `internal/` packages.
  The root requires it at `v0.0.0` with a `replace` to `./lymnet`, and there is no `go.work`.
  `cmd/lym/networkmodule_test.go` holds the two `go.mod` files to this:
  the module's path, no requirement on the root module, and the root's `go` line and dependency versions.
- **Its own base packages.** The module cannot import `internal/`, so it has one owner each for JSON records, locks,
  temp directories, links, file watches, process starts and git, under `lymnet/internal/` and `lymnet/spawn`.
  `records` keeps unknown keys by the same merge rules as `internal/state`.
  `filelock` has no refusal for a lock path inside a tracked tree, since the module writes none.
  `cmd/lym/networkowner_test.go` holds each of these but links to its owner,
  within the static shapes its header names;
  `internal/fslink/linkcalls_enforcement_test.go` holds links.
- **What the program hands in.** The module takes the state directory, the install's temp directory
  and the log function from its caller (`internal/netstate`, `lymrelease.Machine.TempDir`, `spawn.SetLog`).
- **Shared names.** Release, peer and farm names that both modules use are declared in `lymnet/netdirs`,
  and `lymdirs` takes them from there.
- **Test support.** The module has its own test main, tier check (reading `LYM_TEST_TIER`) and release kit.
  `internal/testkit/farmkit` is the one place outside `lymnet/testkit` whose non-test files may import them,
  until that kit moves into the module.
- **Gate behavior.** A tier run stops at its first failing invocation,
  so a root failure leaves the nested module unrun until it is fixed.
  A green commit serves as a diff base only when it is whole-green in the root module and every covered nested one.
  A wildcard typed above the module, such as `./...`, still holds none of its packages.
  `//lym:guard` and `//lym:only` markers are read in the root module alone.

## To check

- Importer vet run (`importersOf` in `internal/gatecli/changereach.go`):
  check that a changed `lymnet` package compiles its importers in the root module.
  Listing one module at a time missed them; `impactset.DependentsAcrossModules` now builds one graph.
- Red-first run (`redFirstCall.run` in `internal/gatecli/redfirst.go`):
  check that a changed `lymnet` test runs inside `lymnet` and is judged.
  Running it from the root module left it unjudged.
  The fix has tests of the chosen directory and test names, but no end-to-end red-first run of a nested test was made.
- With a `lym` built from this branch, run `lym gate test ./lymnet/testkit/testmain`.
  A `lym` without this change runs it from the root module and fails in setup.

## Merge danger

**Door:** two-way
**Blast radius:** farm
