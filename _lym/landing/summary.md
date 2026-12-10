# Pin GOTOOLCHAIN=local and -mod=readonly on Go calls on a worktree

lym runs the Go tool on a worktree's module outside any tent, and until now it left `GOTOOLCHAIN` at its default `auto`.
A `go` or `toolchain` line in a `go.mod` an agent wrote could then make go download another Go release and run it.
This closes proposed changes 2 and 8 of `docs/research/llm-code-run-unconfined.md`.

## What changes

A new stdlib-only leaf package, `internal/gocmdenv`, holds two environment pins:

- `Local` returns a copy of an environment with every `GOTOOLCHAIN` entry dropped and `GOTOOLCHAIN=local` appended last.
- `LocalReadOnly` also replaces every `GOFLAGS` entry with one that holds the last `GOFLAGS` value a child would have seen,
  with `-mod=readonly` appended,
  so a go command that would change go.mod or go.sum fails instead of writing either.

Both take a whole environment, nil standing for the process's own, as `exec.Cmd.Env` does, and neither changes its argument.

`LocalReadOnly` now wraps the environment of:

- the gate's prebuild of `cmd/lym` (`internal/gaterun/prebuild.go`) and its source-key go runs (`internal/gaterun/sourcekey.go`);
- the `go list` that expands a tier's package pattern (`internal/gatecli/green.go`);
- the three `go list` calls of `internal/impactset` (`derive.go`, `guards.go`, `mains.go`).

`Local` alone wraps the farm's hub-side Go calls:
the module archive in `internal/farmlisten/dependencies.go` and the `go env GOVERSION GOROOT` toolchain read in `internal/farmlisten/language.go`.
To carry that environment, `runToolchain` in `internal/farmlisten/provision.go` takes an `env` argument;
the .NET, uv-Python and Node toolchain reads pass nil and keep the process's environment.

The package is registered as a leaf in `pattern/PATTERN-leaf-packages.md`, `docs/overview.md` and `docs/shared-libs/README.md`,
and the study's outcome line now records changes 2 and 8 as made.

## Design decisions

- One shared package rather than a per-caller `GOTOOLCHAIN=local` append:
  every caller gets the same drop-then-append handling, so an inherited `GOTOOLCHAIN` or `GOFLAGS` entry anywhere in the environment cannot override the pin.
- `-mod=readonly` is appended to the existing `GOFLAGS` value rather than replacing it, so flags a caller or tier sets still reach go.
- The farm's hub side gets `GOTOOLCHAIN=local` only, not `-mod=readonly`:
  its calls read `GOMODCACHE` and the toolchain,
  and `go mod download <module>@<version>` fetches the module versions the cache lacks into it;
  none of them builds or lists the worktree's packages.
- With the pin, the farm's toolchain read names the go on PATH whatever release a worktree's go.mod names,
  which the `farmlisten` package doc and `Provision`'s doc now state.

## Tests

- `internal/gocmdenv/gocmdenv_test.go` table-tests both pins: the entry order, every `GOTOOLCHAIN` entry replaced, the last `GOFLAGS` value kept, and the argument left unchanged.
- `internal/gocmdenv/leaf_enforcement_test.go` holds the package to the standard library.
- `TestModuleMainPackagesRunsTheStartedGoWhateverTheToolchainLine` in `internal/impactset/mains_integration_test.go`
  sets `GOTOOLCHAIN=auto` and `GOPROXY=off` and lists a module whose go.mod names `toolchain go1.999.0`;
  it passes only when the listing runs the started go instead of switching releases.

## To check by hand

- A worktree whose go.mod `go` line names a release above the installed one now fails the gate's prebuild, its package listing and `impactset`'s listings instead of switching releases.
  A `toolchain` line above the installed release is ignored, and the run goes on with the started go.
  Confirm the go on PATH of each machine that runs the gate meets this repository's `go` line.
- A worktree whose go.mod or go.sum is out of date now fails the prebuild, the source-key runs, the package-pattern listing and `impactset`'s `listPackages`,
  instead of letting a `GOFLAGS=-mod=mod` from the environment rewrite those files.
  The two `impactset` listings that pass `-e`, `modulePackageDirs` and `ModuleMainPackages`, record such an error on the package and may return partial results instead of failing.
  No test covers the read-only pin's failure path.

## Merge danger

**Door:** two-way
**Blast radius:** gate
