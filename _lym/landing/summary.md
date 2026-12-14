# Widen targeted gate calls to what a change can break

A targeted `lym gate test` call could pass while tests that judge the change never ran.
This change closes four such gaps in `internal/gatecli`.

## Importers of the changed packages are compiled

A `--gate card` call, a key of scope `own` and a `diff` key that a low-risk change narrows run the change's packages alone.
A change that closed an import cycle through another package's test files therefore passed them, and the cycle showed only at a later call.
Such a scope now names the packages whose build or tests import the changed packages, test imports included, through `impactset.DependentPackages`.
A `go vet -tags tier0` run over those packages compiles them with their tests, after the listed tiers and before the guard step, and a stderr line names them.
It reuses the existing vet step's run shape, so it holds one slot, takes part in the green record and stops no later run.

## `--guards` beside explicit targets reaches the branch's change

`lym gate test --guards ./internal/gatecli` ran every `//lym:guard` test, but no test of the packages the branch's change reaches.
A branch whose tmux recordings were stale passed it, and only `--guards` with no target, which takes its scope from the whole diff, failed.
`--guards` beside explicit targets now derives the impacted set of the diff from the merge base with the parent branch (`targetsReach` in the new `changereach.go`).
Within the guard step's module, the vet run compiles the impacted packages the targets leave out.
The guard step also runs the impacted packages' tier0 and tier1 tests whose file imports `internal/testkit/tmuxrec` or `internal/testkit/ghrec`, beside the guard tests.
A worktree with no parent branch, or a diff that does not narrow, adds neither and says so on stderr.

## A card gate names the card's tests it does not run

A card whose own test belonged to a tier its gate neither runs nor covers, such as tier2, passed with that test never run.
A `--card` call now prints one stderr line per tier and package naming the tests of the change's test files that no run of the call reaches.
Each line carries the call that runs them through their tier, `lym gate test --tier <n> <package> -- -run '^(<names>)$'`, which a run agent's tmux-tier call accepts.
Manual tiers are left out, since only a call that names them runs them.

## Farm passes over approval-store and farm-sandbox skips

The farm gate already reran, on this machine, the tests a passing farm attempt skipped for a missing host capability, but only when the skip reason named Landlock or the user bus.
The Landlock case therefore already held on the current tree.
A test that found no writable directory for tenter's approval store, such as the strand broker smoke test, and a test that skipped itself through `farmkit.SkipInsideFarmRun`, passed the farm unrun.
`missingCapabilitySkip` now matches `approval store` and `skipped inside a farm run` too, so those tests run on this machine after the farm pass, and a local pass with such a skip is not recorded green.

## Design decisions

- The importer compile is a vet run, not a `go test` run: `go vet` type-checks test files and reports import cycles without linking or running a test binary per importer.
- It compiles under the tier0 tag only. A test file that only another tier's build tag adds waits for that tier's run, as the existing vet step's bound states.
- The recording tests are found by import of a recording kit, the way the prebuilt-binary check finds `internal/testkit/lymbin`, and are capped at tier1, so a test that records against a real tmux or GitHub never joins a guard step.
- The unrun-test report names tests rather than running them, so a card gate never starts a tmux tier on its own.
- `cardDependents`, `cardChanges` and `parentMergeBase` moved from `scope.go` into `changereach.go` to keep `scope.go` under the file-length cap.

## Tests

- `TestCounters` gains the approval-store and farm-sandbox skip reasons as tool skips; it fails on the base.
- `TestUnrunEditedTestLines` covers the unrun-test lines.
- `TestRecordingTests` covers which tests replay a recording.
- `TestPlanTierRuns` gains the importer vet run's place in the plan.
- `TestImportersOf_NamesThePackagesWhoseBuildOrTestsImportTheChange` and `TestScanGuards_RunsTheRecordingTestsBesideTheGuardTests` cover the importer listing and the guard step's recording tests over a temp module.

## Merge danger

**Door:** two-way
**Blast radius:** gate
