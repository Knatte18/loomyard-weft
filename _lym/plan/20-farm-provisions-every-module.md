# Card 20 — farm-provisions-every-module

**Edit:**
- `internal/farmlisten#worktreeModules`
- `internal/farmlisten#WorktreeDependencies`
- `internal/farmlisten#goSumDependencies`
- `internal/farmlisten#goSumDependencies.worktreeDependencies`
- `internal/farmlisten_test#TestWorktreeDependencies`
- `internal/farmlisten/doc.go`
- `internal/gatecli/farmdoc.go`
- `internal/gatecli#getTheModulesItLacks`
- `internal/langtable#DependenciesGoSum`
- `internal/farmwire#LeaseRequest`
- `docs/languages.md`

**Uses:**
- `internal/gatecli/doc.go`
- `internal/langtable/doc.go`
- `internal/farmwire/doc.go`
- `internal/farmwire_test#TestDecodePairing`

**After:**
- `17-nested-modules-in-impactset`
- `18-gate-runs-nested-modules`

**Intent:** Name to the farm the module versions of every `go.sum` a run resolves from, not the root's alone.

`worktreeModules` reads the `go.sum` of the worktree's root and then of each directory `impactset.NestedModules` gives for it.
Each version is named once, in the order first read, and is `MetadataOnly` only when every line naming it, in every file, names its `go.mod` alone.
A module with no `go.sum` names none.
A `go.mod` that does not parse is an error, as an unreadable `go.sum` is, so the run stays on this machine with that cause.
The doc comments and the two package docs say "each module of the worktree".
So do the comments of `DependenciesGoSum` and of `LeaseRequest`'s dependencies and the `go-sum` entry of `docs/languages.md`, where nothing else changes.

Tests:

- `TestWorktreeDependencies`, `tier0`, gains a row with a replaced nested module:
  one version only its `go.sum` names, one both name, and one that is metadata-only in the root's file and whole in the nested one.
  It adds under 1 second to one `tier0` run.
- `getTheModulesItLacks`, part of the `tier1` farm run, gains a subtest on the rig's live farm.
  The root requires one proxy module and replaces `./net`, which requires the other, and each `go.sum` names only its own.
  With an empty module cache on this machine, the tier0 call runs both modules' tests on the farm and passes two tests.
  The helper that reads the last record takes the expected count of passed tests, and the cleanup removes `net`.

**ImpactSummary:** A Go worktree with no replaced nested module names the same dependencies in the same order.
