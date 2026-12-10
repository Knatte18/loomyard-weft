---
round: 1
focus:
  - "Coverage of the goal's list: check every go invocation in gaterun/prebuild.go, gaterun/sourcekey.go, gatecli/green.go, impactset (derive.go, guards.go, mains.go) and farmlisten (dependencies.go, language.go) now carries the pins the goal names (both pins on gate and impactset, GOTOOLCHAIN=local only on farmlisten), and whether any go run in these packages was missed."
  - "The goal says to follow farmserve, which already sets these pins for its own runs. Settle whether the new internal/gocmdenv package and farmserve's existing GOTOOLCHAIN/GOFLAGS handling now encode the same rule twice, and whether their merge semantics agree (which GOFLAGS entry wins, entry order, dropping duplicate GOTOOLCHAIN entries)."
  - "gocmdenv.pinned: check that its handling of a nil env, of duplicate GOFLAGS/GOTOOLCHAIN entries and of a GOFLAGS value that already holds a -mod= flag (for example -mod=vendor or -mod=mod) does what the doc comments claim. Also check how go treats a -mod flag given twice in GOFLAGS, and whether appending -mod=readonly changes behaviour for a module that has a vendor directory."
  - "farmlisten: DependencySource.moduleArchive reassigns s.Env on a value receiver before s.run. Confirm every go run of the archive path (go env GOMODCACHE, go mod download) sees the pin. Then settle how goEnvToolchain.callerToolchain now behaves when the worktree's go.mod names a release above the local go: it used to report the switched release and may now fail. Is that change intended by the goal and documented in farmlisten/doc.go and provision.go?"
  - "runToolchain gained an env parameter that every non-Go caller passes as nil. Check that the signature change is consistent across language.go, node.go and any other caller, and that 'nil means this process's' matches exec.Cmd semantics."
  - "Tests: TestModuleMainPackagesRunsTheStartedGoWhateverTheToolchainLine covers only mains.go. Settle whether the other changed call sites (derive.go, guards.go, green.go, prebuild.go, sourcekey.go, farmlisten) need or lack a test that would fail without the pin, and whether the test's 'go 1.26' line ties it to the repo's go version in a way that stays correct. Also check gocmdenv's TestPins: do its cases match the doc's stated contract (entry order, argument left unchanged)?"
  - "Repository conventions for the new leaf package: whether testmain_test.go running a pure stdlib package under tmuxkit.Main, the leaf-enforcement test, and the PATTERN-leaf-packages, docs/overview.md and docs/shared-libs/README.md entries match how sibling leaves such as toolfloor and dotgit are set up. Also check that the new and changed comments follow the repository's comment conventions."
  - "Commit messages: whether the Root-Cause trailer and the bodies accurately describe the diff, including the farm hub side's 'go mod download' claim and the 'none of the gate's runs rewrites go.mod or go.sum' claim. Tier shells still run go test with the inherited environment."
---

The decision record holds only a Goal section (no rulings, no plan), so the answer key is the goal's
"What to build" list. The diff adds a new leaf package `internal/gocmdenv` and wires it into the listed
call sites. Round 1 should settle whether the listed call sites are complete and whether the new package
departs from farmserve's existing behaviour, which the goal says to follow. It should also settle the
behaviour change on the farm hub's toolchain probe, the `-mod=readonly` interaction with vendored modules
and with GOFLAGS that already hold `-mod`, and whether the tests cover the changed call sites.
