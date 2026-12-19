# Card 7 — loomcli-badreed-steps

**Edit:**
- `internal/loomcli#TestLoomVerbsOverABadReedPair`

**Delete:**
- `internal/loomcli/stencilpins_integration_test.go`
- `internal/loomcli#TestLoomResumeRefusesWithoutLiveDriverAndBootstrapHealsAnOriginRecord`

**Create:**
- `plan:internal/loomcli#TestLoomResumeReconcilesThenRefusesWithoutALiveDriver` -> `func TestLoomResumeReconcilesThenRefusesWithoutALiveDriver(t *testing.T)`

**Extends:**
- `.scratch/test-cut-loom-plan-ledger.md`

**Uses:**
- `internal/loomcli#seedStencilCopies`
- `internal/loomcli#editInstalledStencil`
- `internal/loomcli#executeLoom`

**Intent:** Give the stencil-pin flow and the origin-record heal a home in `TestLoomVerbsOverABadReedPair`, and cut the resume flow to its own assertions (D2, D4).
Both new steps enter only through `lym loom step`, as `PATTERN-loom-core` asks, never through the unexported `c.wire` or `c.seedAndCommitBootstrap`.

Two steps join `TestLoomVerbsOverABadReedPair` (`internal/loomcli/smoke_prebootstrap_integration_test.go`), in this order:
1. The origin-record heal, right after the step "step refuses with the bootstrap kind at reed Up", whose bootstrap passes in that state.
   It removes the tracked origin record and commits the removal,
   writes the record back uncommitted with `fabricengine.WriteOrigin`, over a `fabricengine.NewMutations` of the hub root, and the parent the removed record named,
   enters through `lym loom step`, whose bootstrap commits the record before reed Up refuses,
   and asserts the origin record's path clean in the records worktree.
   It guards run state: an untracked origin record would fail `fabricengine.Clean`'s first precondition row for good.
2. The first-seed-only stencil pins, right after the heal and before the step that seeds a wrong parent.
   It reseeds a tapestry run, gives the hub's stencils directory the reconciled copies with `seedStencilCopies`, drops the run's status file,
   removes the run's pins file at `shedrun.StencilPinsFile` where one is left from an earlier step's first seed,
   and enters through `lym loom step`, whose bootstrap seeds and writes the pins before reed Up refuses (`internal/loomcli/arm.go:720,733`; `sharedbootstrap.go:149-176`).
   It asserts with `shedrun.ReadStencilPins` that the pins exist and equal `stencilstore.Pins` over the hub's stencils directory.
   It then edits an installed stencil with `editInstalledStencil`, enters through `lym loom step` again,
   and asserts that the pins still equal the value taken before the edit.
   The rule it pins is `seedAndCommitBootstrap`'s `seedErr == nil` guard around `writeStencilPins`, which stays in `loomcli` (D2).
The wrong-parent step that follows reads a seeded run, so it removes the seed the stencil step left before it writes its own, as it does today.
The test's doc comment lists the two new steps.

`internal/loomcli/stencilpins_integration_test.go` is deleted whole.
It holds one test, `TestSeedAndCommitBootstrap_PinsStencilsOnTheFirstSeedOnly`, whose case is the stencil step above.
`stencilpins.go` and `stencilpins_test.go` stay.

`resumerefusal_integration_test.go` keeps one test, `TestLoomResumeReconcilesThenRefusesWithoutALiveDriver`, over `providerlessHubRegistration` with its seeded go-driver run.
It is the old test's first case: resume reconciles, writes the build stamp, refuses, and leaves reed's state file absent.
Its assertion of the refusal's words goes, since `loomcore.NoLiveDriverRefusal` decides them with rows in `internal/loomcore/driverstrand_test.go` (D2);
the step asserts only that resume refuses.
The old test's second case is the heal step above.
The file's header comment names the one test it keeps.
A repository search for the two removed test names and the deleted file name, `grep -rn` over the tree outside `docs/research` and `docs/benchmarks`, finds no other text naming them.

The ledger's `loomcli` section gets one line per removed test: the stencil-pin test to the new bad-reed step, the old resume test to its two homes, and the refusal words to `internal/loomcore/driverstrand_test.go`.
The two bootstraps the new steps run add their git calls to `TestLoomVerbsOverABadReedPair`; the stencil-pin test's own temp-dir seeding goes with its file, and D4's git-call criterion counts the net.

**ImpactSummary:** Moves two tier1 cases into the bad-reed pair flow and deletes one tier1 file; only loomcli's tier1 test files change, and no fixture builder call site is added.
