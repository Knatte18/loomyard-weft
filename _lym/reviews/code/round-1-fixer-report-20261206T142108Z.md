---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The proposed change had versionParts also report a pre-release flag, which changes its signature for every caller; a separate isPreRelease helper beside it does the same ordering without touching them."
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
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
---

F3 and F14 are `decision`-class findings held by the parent; this report leaves them out.

## Changes

Each group is one commit.

- F1, F15 (`internal/farmlisten/provision.go`, `internal/gatecli/farm.go`, `internal/gatecli/farm_test.go`):
  `ProbeContext` marks a context as a polling probe, and `runToolchain` logs its spawn and end lines at Debug under it.
  The listener's anchor recheck passes `ProbeContext(ctx)`; the start-time read stays at Info.
  `listenerDrainCause` names an anchor toolchain the listener did not read at start without quoting an empty version.
  Red-checked: `TestListenerDrainCause/AnAnchorToolchainTheListenerDidNotReadAtStart` failed with the new case's guard broken,
  with the cause still reading `not to the "" the listener provisions`.
  Not red-checked: the Debug level of F1, which no test pins.
- F2 (`docs/python-hub.md`): each tier key in the prose is named in full, `gate.tiers.<tier>.<key>`. The yaml blocks are unchanged.
- F4, F6, F17 (`internal/farmlisten/uvlock_test.go`, `internal/farmlisten/pymarker.go`):
  - F4: `TestArchiveRefusesAWheelWhoseSHA256IsNotTheLocks` serves two wheels from an `httptest` server, one of them not the lock's bytes.
    It asserts the error names the SHA-256 of the substituted wheel, and that no file of it or `.part` file is left in the wheel root.
    Red-checked: with the mismatch condition in `writeWhole` disabled, `Archive()` returned a nil error and the test failed.
  - F6: `isPreRelease` orders a pre-release below its release in `compareVersions`.
    The `TestEvalMarker` row `python_full_version < '3.13'` on `3.13.0rc1` is true.
    Red-checked: with the ordering guard broken, that row returned false and failed.
  - F17: the three `TestEvalMarker` rows are deleted. The commit carries a `Loosened-Check` trailer.
- F5 (`internal/farmlisten/uvlock.go`, `internal/farmlisten/dependencies_test.go`, `internal/gatecli/farmroute_test.go`):
  `readLockedPackages` reads the toolchain first and returns no package for one with no version, before it reads `uv.lock`.
  Two existing tests asserted the uv.lock refusal through a toolchain with no version, which the reorder now answers with no package.
  The refusal row of `TestWorktreeDependencies` moved to `TestWorktreeDependencies_APythonHubWithNoUVLockIsRefused`, with a versioned toolchain.
  `TestFarmBar` settles the call's one toolchain read before each row, so no row starts a toolchain program.
- F7 (`internal/farmlisten/state.go`, `internal/farmlisten/state_test.go`):
  `ToolchainCause` returns "" for a record that lists no provisioned toolchain.
  Red-checked: `TestToolchainCause/ARecordWithNoProvisionedToolchainsLeavesTheToolchainToTheFarm` failed with the guard broken,
  returning the anchor-lacks cause.
- F8 (`internal/gateslot/template.yaml`): the `farm.toolchains` comment names go, dotnet or python and says a python entry sends no wheels.
- F9 (`docs/overview.md`): the listener paragraph names Python and the uv-managed CPython.
- F10, F12 (`docs/gate-farm.md`): a python entry in `gate.farm.toolchains` sends its CPython alone, and the python passage names the language table's `python` row.
- F11 (`pattern/PATTERN-sole-parsers.md`): the held marker joins the list of formats with a sole parser.
- F13 (`internal/gatecli/farmchoice_test.go`): the row `APythonHubWithNoUVLockKeepsTheRunLocal` is deleted. The commit carries a `Loosened-Check` trailer.
- F16 (`internal/farmlisten/dependencies.go`): the `DependencySource.Program` comment no longer names go or dotnet alone.

Every red-check break was restored by editing the code back, and `git diff` showed none of the breaks left.
`lym gate test` of `./internal/farmlisten`, `./internal/gatecli` and `./internal/gateslot` passed after the last code commit,
and `./internal/gateslot` and `./internal/gatecli` passed once more after the doc commits.
`lym loom lint-comments` reported ok.

## Self-check

Forks: fix-code-correctness, fix-consistency, fix-proposal and fix-affected-set all returned a report.

- fix-consistency, LOW, `docs/overview.md:1163` still says a run sends the lock files' dependencies for each extra language: fixed.
- fix-affected-set, LOW, the same line: fixed, merged with the finding above.
- fix-consistency, LOW, `docs/gate-farm.md` prose names `farm: false` and `results: junit` by their leaf: fixed.
  The review located F2 in `docs/python-hub.md` alone, and the same defect stood in this file.
- fix-affected-set, LOW, the same lines: fixed, merged with the finding above.
- fix-code-correctness: no findings.
- fix-proposal: no findings.

fix-affected-set left F11 and F7 unchecked, by its own list.

## Gate finding

The verify gate failed `internal/gatecli.TestFarmPair` in tier1: `ssh -G` exited 255 with
`Bad owner or permissions on /etc/ssh/ssh_config.d/20-systemd-ssh-proxy.conf`, so the test never reached the refusal it asserts.
That file is a root-owned link outside this worktree, and no changed file touches the pair code or its test.
Run on the farm machine `septim`, `lym gate test --tier 1 ./internal/gatecli -- -run 'TestFarmPair$'` failed the same way.
Run with `--host local`, it passed, with tier1 reporting passed 1 and failed 0.
No code was changed for it.
The farm machine's `/etc/ssh/ssh_config.d` ownership is for the operator to repair.
The verify gate reported the same failure a second time, in `verify-5.log`, so the cause persists.
`internal/gatecli/farmssh.go` and `pair_integration_linux_test.go` are unchanged since the merge base,
so the test fails there on code this task did not touch.
The test passes on this machine, and a repair of the farm machine's SSH config is the way forward.
The failure is an environment failure that passes with `--host local`.
The parent filed it as T18 farm-ssh-config-owner, so it is not this task's, and the parent settles the escalation over it.

## Disputed

None.

## Deferred

None.

## Rulings

None.
