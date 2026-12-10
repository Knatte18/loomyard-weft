# GOTOOLCHAIN=local and -mod=readonly on lym Go calls around the gate and the farm hub side

`go-toolchain-local` · Task · bug, gate, farm · starting · Worktree-Create

## Why

The study `docs/research/llm-code-run-unconfined.md` (paths 2 and 8):
lym runs the Go tool on the worktree outside every tent, with `GOTOOLCHAIN` at its default `auto`.
The `go` and `toolchain` lines of a `go.mod` an agent writes then make it download and run another Go release.

## What to build

Set `GOTOOLCHAIN=local` and `GOFLAGS=-mod=readonly` on:

- the gate's prebuild and source key (`gaterun/prebuild.go`, `gaterun/sourcekey.go`);
- the gate's package expansion (`gatecli/green.go`);
- `impactset`'s `go list` calls;
- the farm's hub-side Go calls (`farmlisten/dependencies.go`, `farmlisten/language.go`), `GOTOOLCHAIN=local` only.

The farm already sets these for its own runs (`farmserve`); follow that.
