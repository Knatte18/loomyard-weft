# Pin GOTOOLCHAIN=local on go runs around the gate and farm hub side

## Why

lym starts `go` on a worktree's module with the environment it inherited.
There `GOTOOLCHAIN` is at its default `auto`, so a `go` or `toolchain` line in the module's go.mod naming a newer release makes go download that release and run it in its own place.
These runs happen outside any sandbox, and an agent writes the go.mod they read (paths 2 and 8 of `docs/research/llm-code-run-unconfined.md`).
The farm server already pins its own runs this way: its `go` row sets `GOTOOLCHAIN=local` and `-mod=readonly`.

## What changes

- New stdlib-only leaf `internal/gocmdenv`.
  `Local(env)` returns a copy of env whose one `GOTOOLCHAIN` entry, last, is `GOTOOLCHAIN=local`.
  `LocalReadOnly(env)` also appends `-mod=readonly` to the `GOFLAGS` value a child would see, which is the last `GOFLAGS` entry.
  A nil env stands for the process's environment, as `exec.Cmd.Env` treats it.
- `GOTOOLCHAIN=local` plus `-mod=readonly` (`LocalReadOnly`) on:
  - `gaterun`'s `go build` of the prebuilt `lym`, and the `go env` / `go list -deps` runs that key its source (`prebuild.go`, `sourcekey.go`);
  - `gatecli`'s `go list` that expands a tier's package pattern (`expandPackages` in `green.go`);
  - every `go list` in `impactset` (`derive.go`, `mains.go`, `guards.go`).
- `GOTOOLCHAIN=local` alone (`Local`) on the farm hub side:
  - `go env GOVERSION GOROOT` in `farmlisten`'s go-env toolchain read;
  - `go env GOMODCACHE` and `go mod download` in `DependencySource.moduleArchive`.
  `runToolchain` now takes an env argument; the other kinds pass nil, which keeps their behaviour.
- Package docs of `gaterun`, `gatecli`, `impactset` and `farmlisten` state the pins.
  `PATTERN-leaf-packages`, `docs/overview.md` and `docs/shared-libs/README.md` list the new leaf.

## Design decisions

- The pins live in one leaf package instead of in each caller.
  `impactset` cannot import `gaterun`, whose `FinalEnv` does a similar GOFLAGS merge.
  Each pin is applied where the `exec.Cmd` is built, so no caller can start one of these go runs without it.
- The farm hub side sets only `GOTOOLCHAIN=local`.
  Its runs are `go env` and `go mod download` of named module versions, which read the worktree's go.mod only to choose a release and never rewrite it.
  The farm server's other settings, such as `GOENV=off` and `GOSUMDB=off`, stay off the hub side.
  The hub keeps the user's go settings, such as `GOPROXY` and `GOPRIVATE`, which a download needs.
- `LymBuild.Env` keeps its meaning (nil is the process's environment); the pin is applied over it inside `gaterun`.
  A change to the pinned values changes the `go env` the source key hashes, so every stored prebuilt `lym` is rebuilt once.

## Tests

- `TestModuleMainPackagesRunsTheStartedGoWhateverTheToolchainLine` (impactset, tier1) sets `GOTOOLCHAIN=auto` and `GOPROXY=off`.
  It then lists a module whose go.mod says `toolchain go1.999.0`.
  Before the change go tries to switch to that release and the listing fails; with the pin the listing runs on the started go and returns `.`.
  It is not parallel because it sets the environment.
- `TestPins` (gocmdenv, tier0) has one row for each way the pins merge: a GOTOOLCHAIN entry replaced, a GOFLAGS entry merged or added, and the argument left unchanged.
- A tier0 leaf test holds `internal/gocmdenv` to the standard library.

## Risks

- The farm's toolchain read now reports the go on PATH even when a go.mod's `toolchain` line asks for a newer one.
  The local gate's tier commands are untouched and still run under the inherited `GOTOOLCHAIN`.
  When a worktree's go.mod asks for a newer toolchain, a farm run and a local run of the same tier can therefore use different releases.
  A go.mod whose `go` line is above the local release now fails these listings and builds with go's own message, where before go downloaded the newer release.
- With `-mod=readonly`, a module that relies on a `vendor/` directory and the vendor mode go picks by default now lists and builds from the module cache instead.

## Merge danger

**Door:** two-way
**Blast radius:** gate
