---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "The `## Design decisions` bullets now split the outcomes as the code does: this machine leaves out an unknown toolchain (`farmExtraToolchains`) and unreadable or unsendable extra dependencies (`farmDependencies`, `runFarmAttempt`) with a warning; the farm fails the Provision on an extra distribution it cannot open or keep (`beginProvision`, `machine.provision`); and a lease request past `MaxFrameBytes` keeps the run local."
  - id: F2
    status: resolved
    answer: "Both calls the record allows were made and `## Verification` reports each: tier1 ran the installed lym, which lacks this change, and ran no test; tier2 was refused before it started. The record's own fallback for a call that runs the installed lym applies, since any farm call from this session runs that same binary, and the description says so and counts the in-tree tests as the proof."
  - id: F3
    status: resolved
    answer: "`TestRunSession` now has the rows `EachDependencyStreamIsKeptInItsLanguagesCache` and `AnExtraStreamAloneIsReadAheadOfTheTree`, the second with `DependencyBytes` 0. They assert the Go module file in the module cache, the NuGet file in the NuGet folder and the tree's file intact. They passed on farm:septim in this round's tier1 run."
  - id: F4
    status: resolved
    answer: "`decodeConfig` refuses a language listed twice in `gate.farm.toolchains`, naming the key through `keyName`, and `TestLoadConfig` has the row with the exact error."
  - id: F5
    status: resolved
    answer: "`docs/gate-farm.md` now says none of a language's dependencies is sent when this machine cannot send every one the farm needs, matching `packageArchive`, which fails the whole group on any lacking package, and `runFarmAttempt`, which skips that group's stream."
  - id: F6
    status: resolved
    answer: "The frame-cap refusal now reads \"the lease request naming the %d dependencies of the worktree\" and no longer credits the count to the hub's language."
  - id: F7
    status: resolved
    answer: "`docs/overview.md` names `gate.farm.toolchains` in the farm passage, with what the farm and a run get for each language."
  - id: F8
    status: open
  - id: F9
    status: open
  - id: F10
    status: resolved
    answer: "`machine.provision` has no nil-spool branch, so `storeToolchain` removes every stream's staging directory, and `discardToolchainStreams` removes the rest after a failure. The update test builds its stream with a spool."
findings:
  - id: F1
    carries: F8
    severity: LOW
    class: decision
    location: "_lym/landing/summary.md#Design decisions"
    summary: The decision entry gives this hub gate.farm.toolchains set to [dotnet], but the change leaves the hub's config unset, so after the merge the ten tests still skip on the farm until someone sets it.
    fix: "Leave the code as it is. The setting is hub-wide config, which a task session cannot write. The hub orch or the operator applies `lym config gate --set farm.toolchains=[dotnet]` from the prime worktree once a lym of this change runs the hub's farm listener, or rules that it stays a step after the merge."
  - id: F2
    carries: F9
    severity: LOW
    class: decision
    location: internal/gatecli/dotnettestpackages/packages.lock.json
    summary: The lock file sits in internal/gatecli/dotnettestpackages/, not under internal/gatecli/testdata as the decision entry names, and no record entry approves the move.
    fix: "Leave the file where it is: `skippedDirNames` in `internal/farmlisten/dependencies.go` holds `testdata`, so a lock file there would never be read and the farm would get no package. The parent records the location or rules otherwise."
---

### [LOW] The hub's `gate.farm.toolchains` stays unset

**Location:** `_lym/landing/summary.md#Design decisions`

**Issue:** Carried from round 1 (F8), held by the parent, and no added entry settles it.
The record's decision names `[dotnet]` for this hub, and the change description says the hub's own config is not part of this change.
Until the hub sets the key, the farm still skips the ten .NET fixture tests.

### [LOW] The lock file lives outside `testdata`

**Location:** `internal/gatecli/dotnettestpackages/packages.lock.json`

**Issue:** Carried from round 1 (F9), held by the parent, and no added entry settles it.
The record names `internal/gatecli/testdata`.
The lock-file walk skips `testdata`, so the move is needed for the file to be read at all.
The README beside the file and the change description both explain this, but the record does not yet approve the location.

## Round notes

Every focus entry was driven:

- `TestRunSession` holds the stream order, the per-language caches and a 0-byte own-language stream.
  An own archive of no file has `Size` 0 and its `Write` writes nothing, so the caller and the farm agree on that case.
- The summary's failure claims match `farmDependencies` (warn and skip on read, refuse past `MaxFrameBytes`),
  `beginProvision` (an `openToolchainStream` failure fails the Provision and discards the streams opened so far)
  and `machine.provision` (a `storeToolchain` failure fails it, and the remaining streams are discarded).
- The duplicate-language case is now refused at config load, so neither the listener's provision nor the farm's `O_EXCL` unpack in `writeEntry` sees a repeated stream.
- The docs match `packageArchive`'s all-or-none group, `moduleArchive`'s `go mod download` retry and `runFarmAttempt`'s skip of an unsendable group.
- The staging directory of every stream is removed: on success and failure by `storeToolchain`'s deferred removal, and otherwise by `discardToolchainStreams`.

`lym gate test --tier 0 --tier 1` over `internal/farmserve`, `internal/gateslot`, `internal/gatecli` and `internal/farmlisten`, filtered to the changed tests, ran on farm:septim: 167 passed, 0 failed, 0 skipped.
