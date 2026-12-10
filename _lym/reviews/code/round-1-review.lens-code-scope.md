```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the goal points that ask for it, and checked that every goal point is built.

**Decisions.** These are the goal points of the decision record's `## Goal`. The record has no `Added after Discussion` entries.
- **G1:** `GOTOOLCHAIN=local` and `GOFLAGS=-mod=readonly` on the gate's prebuild and source key (`gaterun/prebuild.go`, `gaterun/sourcekey.go`).
- **G2:** the same two pins on the gate's package expansion (`gatecli/green.go`).
- **G3:** the same two pins on `impactset`'s `go list` calls.
- **G4:** `GOTOOLCHAIN=local` alone on the farm's hub-side Go calls (`farmlisten/dependencies.go`, `farmlisten/language.go`).
- **G5:** follow `farmserve`, which already sets these pins for its own runs.

**Per change:**
- **C1, the new leaf package `internal/gocmdenv`.** This covers `doc.go`, `gocmdenv.go` (`Local`, `LocalReadOnly`, `pinned`), `gocmdenv_test.go`, `leaf_enforcement_test.go` and `testmain_test.go`. It is forced by G1–G4 as the one shared place the pins are applied. It also builds G5, since it uses the same values and the same GOFLAGS merge order as `gaterun.FinalEnv`.
- **C2, `gaterun`.** `prebuild.go:102` and `sourcekey.go:151` now use `LocalReadOnly`. The `LymBuild.Env` field comment and the "Prebuilt lym" section of `gaterun/doc.go` state the pins. This builds G1; the docs are forced edits.
- **C3, `gatecli`.** `green.go:719` in `expandPackages` uses `LocalReadOnly`, and its doc comment plus `gatecli/doc.go` state the pin. This builds G2; the docs are forced.
- **C4, `impactset`.** `derive.go:62`, `guards.go:138` and `mains.go:34` use `LocalReadOnly(nil)`. `impactset/doc.go` states the pin, and `mains_integration_test.go` gains a new test. This builds G3; the doc is forced and the test covers the change.
- **C5, `farmlisten`.** `dependencies.go:401` (`moduleArchive` sets `s.Env = gocmdenv.Local(s.Env)`) and `language.go:126` (`goEnvToolchain.callerToolchain` passes `gocmdenv.Local(nil)`). This builds G4, with `Local` only as the goal asks.
- **C6, `runToolchain`.** The signature gains an `env` parameter (`provision.go:110`). The dotnet and uv-python callers in `language.go` and the node caller in `node.go` pass `nil`. This is forced by C5's use of `runToolchain` with an environment.
- **C7, `farmlisten` docs.** `farmlisten/doc.go` and the `provision.go` comment on the go-env toolchain describe the new behaviour. These are forced by C5.
- **C8, registry docs.** `pattern/PATTERN-leaf-packages.md`, `docs/overview.md` and `docs/shared-libs/README.md` each list the new leaf. These are forced by C1 under the repository's own rules: sibling leaves such as `toolfloor` are listed in all three.

**Per decision:**
- **G1:** built by C2 (and C1). Every go run of the prebuild goes through one of the two pinned sites. `prebuild.go` has one exec, and `sourcekey.go`'s `goOutput` runs both its `go env` and its `go list`.
- **G2:** built by C3. `expandPackages` is the one `go list` in `green.go`, and every caller goes through it (`green.go:530/660/688`, `tierrun.go:880`).
- **G3:** built by C4. The grep shows exactly three non-test exec sites in `impactset`, and all three are pinned.
- **G4:** built by C5 (and C6 for wiring). Those are the only go runs on the hub side. The rest of `farmlisten`'s exec sites run dotnet, uv or node, and `run` in `dependencies.go` is used by the go path only through `moduleArchive`.
- **G5:** built by C1. The values match the go row of `langtable/languages.yaml:42-44` (`GOTOOLCHAIN=local`, `go_flags: [-mod=readonly]`). The merge matches `gaterun/finalenv.go:25-52`, which `farmserve` applies last. Whether the values should be read from the row rather than hard-coded is a design question for the handler or the affected-set lens. No goal point goes unbuilt.

**Findings:** none. Every change traces to a goal point or is an edit a traced change forces, and every goal point is built by at least one change.

No throwaway repositories created. Tool calls made: none.
