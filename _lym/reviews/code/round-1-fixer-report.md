---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
---

F5 is a `decision`-class finding held by the parent, so this report leaves it out.

## What changed

Commits, oldest first:

- `9f972ab5a` F6: `internal/gaterun/export_test.go` exposes `newChildMarker` and `childMarkerToken`.
  `childmarker_test.go` asserts the form `LYM_GATE_CHILD_<pid>_<token>_<n>=1` and a non-empty base32 token.
- `3e7c83143` F7: a `TestReceiveDependencies` row whose `lib` path is a regular file, so the dll's directory is refused and the marker must stay absent.
  `dependencyStream` writes its entries in sorted order.
- `bc519acfa` F14: `cmd/lymfarm/main.go` names the toolchain parent, `-toolchain-parent` and `<dir>/toolchains`.
- `e3bf0ff10` F15: `Run`'s doc in `internal/farmserve/serve.go` names each language's toolchain directory.
- `1f55d6924` F4: an empty commit that carries the `Loosened-Check:` trailer the review gave.
- `387ead9a2` F1, F2, F3, F8, F9, F10, F11, F12, F13, F16, F17, one commit because their files chain:
  - F1: `internal/farmlisten/language.go` holds one `hubLanguage` table keyed by `farmwire.Language`, with go and dotnet rows.
    Each row owns the worktree's dependency reader, the archive, the caller toolchain, the distribution keep filter and the dependency program.
    `WorktreeDependencies`, `DependencySource.Archive`, `CallerToolchain` and `writeToolchainRoot` look the row up and refuse a language with no row.
    `farmwire/dependency.go` holds a `cacheLayouts` table that `HeldFiles`, `IsDependencyFile` and `IsHeldMarker` look up.
    `gatecli/farmroute.go` turns `farmLanguage` into a lookup in `scoperLanguages` and takes the dependency program from `farmlisten.DependencyProgram`.
    `farmserve/runner.go` asks the `language` interface's new `prebuilds()` method.
    `_lym/landing/summary.md` names the rows a new language adds.
  - F2: `CallerToolchain` and `runToolchain` take a directory.
    `runFarmListen` passes the location's anchor path.
    `farmTree` gains `Toolchain`, which `runFarmAttempt` stamps on the request, and a failure to read it runs the tier locally.
    `serveClient` refuses a run whose named toolchain version differs from the provisioned one, when both are non-empty.
    The refusal reaches the call as a fallback: `lease.Run` returns it as an error and `runFarmAttempt` turns that into `fallback`.
  - F3: `worktreePackages` collects each project file and returns an error, naming `dotnet restore`, for a project with no lock file beside it and no assets file as new as itself.
    The `TestWorktreeDependencies` row `DotnetAProjectNeverRestoredIsRefused` covers it, and `DotnetAProjectWithALockFileBesideItIsNamedByIt` covers the lock path.
    The old row `DotnetWithNoFileNamesNone` held a bare project file and expected none; it is now `DotnetWithNoProjectNamesNone` over a non-project file.
  - F8, F9: the change description's door is `one-way` and its blast radius `gate`; `lym loom validate-description` passes.
  - F10: `testdata` joins `skippedDirNames`, and a non-root directory that fails with a permission error is skipped with a Debug line.
  - F11: `farmRoute` keeps a vstest tier with more than one invocation local, in the code, its doc comment and `gatecli/doc.go`.
    `TestFarmRoute` gains an invocations column and rows for two vstest and two go-json invocations.
  - F12: `TestExactVersion` and its `ExactVersion` export are gone.
    The assets fixture of `TestWorktreeDependencies` holds an exact range, a differing range and an open range.
  - F13: `TestFarmLanguage` is gone.
    `TestFarmDependencies` gains a scoper column and a dotnet row over one `packages.lock.json`.
  - F16, F17: `gatecli/doc.go`, the `worktreeTree` env comment and `rerunOnFarm`'s doc name dependencies of either language.
- `e8f5b1e25` and `5aec7f77c`: the self-check's changes, below.
- A final commit repairs the gate's findings: the comment lines this round added that wrapped mid-sentence or ran to 120 characters
  are broken at sentence boundaries, one sentence per line.
  It changes comments only.
- A second gate repair: `TestFarmRunGetsTheModulesItLacks` failed once under the verify run, reading the farm's earlier record as the local run's.
  It passed on two reruns here, so the cause was not reproduced.
  The test read the last record in file order; `lastRecordHost` now reads the record the latest call wrote,
  found by the records that were on disk before it, and the latest of those by start time.
  No production code changed for it, and the test was not red-checked, since no failure of the code it covers was reproduced.
- A third gate repair, which names the likely cause of the same kind of failure:
  `TestFarmRunCancelsAStalledClientAndCarriesAPass` failed because record files are named by the second and the process id,
  so two gate calls within one second list in pid order, and the carried record listed before the run it carried.
  The test rig's `records` helper now sorts by the start of each record's wait.
  No production code changed.
  It was not red-checked, since the order depends on process ids and cannot be forced by a test.

Red-checks, each run with `lym gate test --tier 0` and the code broken before it was restored (`git diff` was empty after each restore):

- F6, `TestNewChildMarkerCarriesThisProcessesPidAndRandomToken`: with the token left out of the marker it failed on the marker form.
- F7, `TestReceiveDependencies/ANuGetPackageWhoseOtherFilesFailToInstallIsNotMarkedWhole`: with the marker deferral disabled it failed because the marker file existed.
- F11, `TestFarmRoute/a_vstest_tier_with_two_invocations_stays_local`: with the invocation clause removed it failed with `true; want false`.
- F13, `TestFarmDependencies/ADotnetHubSendsTheNuGetPackagesOfItsLockFile`: with `scoperLanguages` empty it failed with 0 dependencies.
- F3, `TestWorktreeDependencies/DotnetAProjectNeverRestoredIsRefused`: with the restore check disabled it failed with a nil error.
- F10, `TestWorktreeDependencies/DotnetReadsLockAndAssetsFilesAndSkipsBinAndTestdata`: without `testdata` in `skippedDirNames` it failed decoding `testdata/packages.lock.json`.
- Self-check rows for the bare, comma-less and unbounded ranges: with `exactVersion` accepting a comma-less or differing range, the same test failed on `NoComma.Pack` and `Differing.Pack`.

No test covers the F2 refusal in `serveClient`, and `TestCallerToolchain` calls `CallerToolchain` with an empty directory and runs for Go only.
The review asked for no test of either, so none was added.

`lym gate test` passed tier0 over `farmwire`, `farmlisten`, `farmserve`, `gatecli` and `gaterun`, and tier1 over `farmlisten`, `gatecli` and `farmserve`.
The tier1 run came before the self-check's later documentation and test-fixture changes; tier0 was rerun for `farmlisten` and `gatecli` after them.

## Self-check

Forks returned for all four lenses; their reports are saved beside this file as `round-1-fixer-report.lens-<lens>.md`.

- fix-code-correctness, LOW, Go worktree whose `go env` resolves another version now falls back local, and the Go arm ignores the call's go binary: disputed, `every fix worse` (below).
- fix-consistency, LOW, `docs/gate-farm.md:140` omits the invocation limit: fixed.
- fix-consistency, LOW, the change description's Gate bullet omits the invocation limit: fixed.
- fix-consistency, LOW, `farmlisten/doc.go` and the change description omit the per-worktree toolchain, the refusal and the restore check: fixed.
- fix-consistency, LOW, the fallback "this machine's toolchain for the worktree is unknown" is not named in `gatecli/doc.go`: disputed, `premise false` (below).
- fix-proposal, MEDIUM, a Go worktree whose own `go` differs from the listener's never reaches the farm, and the Go arm ignores `tree.program`: disputed, `every fix worse` (below).
- fix-proposal, MEDIUM, an unrestored project no build uses, or one with a custom `BaseIntermediateOutputPath`, keeps every tier local: disputed, `every fix worse` (below).
- fix-proposal, LOW, the mtime rule keeps the tier local after a project file is touched: disputed, `every fix worse` (below).
- fix-proposal, LOW, F12 dropped the bare, comma-less and unbounded range cases: fixed, three entries added to the assets fixture.
- fix-affected-set, LOW, `internal/farmserve/provision.go:358` branches on `farmwire.LanguageGo`: disputed, `every fix worse` (below).

## Disputed

These are the self-check's findings; no review finding is disputed.

- Go toolchain stamped from the worktree (fix-code-correctness 1, fix-proposal 1), ground `every fix worse`.
  A Go worktree whose go.mod names another Go version would run on the farm under the provisioned version, a toolchain its own build does not ask for.
  The refusal sends it to this machine, where it runs under the version it names, and the listener's own toolchain comes from the same PATH `go`.
  Narrowing the stamp to .NET leaves the same wrong-toolchain run for Go.
  Evidence: `internal/farmlisten/language.go` `goHub.callerToolchain`, `internal/farmlisten/socket.go` `serveClient`, `internal/gatecli/farmattempt.go` `worktreeTree.Toolchain`.
- Unrestored or custom-intermediate-path projects keep tiers local (fix-proposal 2 and 3), ground `every fix worse`.
  The review's premise for F3 is that a restore on the farm reaches for a feed it cannot reach and the tier then fails red.
  Ignoring an unrestored project sends exactly that run, and a local run restores implicitly, so the cost of the check is one local run.
  Evidence: `internal/farmlisten/dependencies.go` `hasCurrentRestore` and `worktreePackages`.
- `provision.go:358` (fix-affected-set 1), ground `every fix worse`.
  The branch fills the Hello's frozen `go_versions` field, which is Go-only by its wire contract.
  A table row would carry that Go-only field into every language.
  Evidence: `internal/farmserve/provision.go:358`, `internal/farmwire/messages.go` (the `GoVersions` field).
- The unnamed fallback in `gatecli/doc.go` (fix-consistency 4), ground `premise false`.
  The consistency fork found no stale statement itself: the paragraph's sentence that any failure before the run starts runs the tier on local slots covers it.
  Evidence: `internal/gatecli/doc.go` farm-run paragraph.

## Deferred

None.

## Rulings

None.
