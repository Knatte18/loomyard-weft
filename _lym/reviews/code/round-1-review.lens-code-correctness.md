```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I ran each changed function and branch with concrete inputs and failures and checked the results.

**Cases run**
- `farmlisten` `hub.provision`, Hello holds neither, the hub's only, or both toolchains: `SendsToolchain`, `SendsExtraToolchains` and the order of what is sent are correct. A failed write of a distribution closes the connection with no end frame. A failed send of an end frame returns. Correct.
- `farmlisten` `serveClient` relay: `ExtraToolchains` are always set from the listener's options, even when the farm's Hello lacked them and they were sent. Correct while the farm's provision succeeded (see F1).
- `farmserve` `connection.control`, two spools with frames for spool 0, then its end, then spool 1: frames reach the right spool. A frame after an open failure, with the list nil, is dropped. `receive` never blocks, so the frame reader cannot stall. Correct.
- `farmserve` `beginProvision`, the second `openToolchainStream` fails on a bad version: the first spool and its staging directory are discarded, `toolchainSpools` is nil and the provision goes down. Correct as cleanup, but see F1.
- `farmserve` `beginProvision`, connection lost mid-stream: `AfterFunc` closes every spool, the current store fails, the later streams are discarded and each store removes its own staging directory. Correct.
- `farmserve` `machine.provision`: when `enterProvision` fails, everything is discarded. When stream 0 stores and stream 1 fails, the down message names stream 1's language and version. Correct. When a stream has a nil spool, `continue` skips its staging removal (F4).
- `farmserve` `provisionPackages`, Go caller with an extra dotnet toolchain: `libunwind8` and `libicu-dev` are each added once. Correct.
- `farmserve` `missingDependencies`: a dependency with `Language` dotnet in a Go run is looked up in the NuGet cache. An unknown language such as `python` counts as missing. Correct.
- `farmserve` `runRequest`: a missing extra toolchain gives a refusal. PATH is the Go dir, then the dotnet dir, then the distribution's. The settings of the two languages share no variable names. `goFlags` for dotnet is nil. Correct.
- `farmserve` `layOutTree`: when the run's own stream has `Bytes` 0, it is skipped and the dotnet stream is read next. The sender's empty `DependencyArchive.Write` writes 0 bytes (`farmlisten/dependencies.go:466-469`), so the two ends agree. Each stream re-creates and removes the same staging directory in turn. Correct.
- `gatecli` `splitMissingDependencies`: empty input, and mixed languages grouped in order of first appearance. Correct.
- `gatecli` `worktreeTree.Dependencies`: an empty language maps to the run's own, and the program is resolved per language. Correct.
- `gatecli` `runFarmAttempt`: an extra group's `ErrPackagesLacking` is warned about and skipped, and that group is not added to `sentMissing`. Each `ExtraDependencies` entry is appended together with its archive, so order and lengths match `layOutTree`. Correct.
- `gatecli` `farmDependencies`: an unknown extra name is warned about and skipped. Extra dependencies that push the request past the frame cap: the whole run leaves the farm, and the message is wrong (F2). A repeated name duplicates the dependencies (F3).
- `gatecli` `farmExtraToolchains`: the hub's own language is skipped, and an unknown name gives a warning. A repeated name gives two entries (F3).
- `gateslot` `decodeConfig`: `toolchains` loads. Correct.

**Findings**

- **F1 — MEDIUM, design.** Location: `internal/farmserve/provision.go` `machine.provision` and `internal/farmserve/connection.go` `beginProvision`.
  - Any failure for an extra toolchain takes the farm down for every run of the hub, Go-only runs included: an open failure, a failed `storeToolchain`, or a failed install of `libunwind8` or `libicu-dev`.
  - The change description says "Failures of an extra language's toolchain or dependencies never refuse a farm run".
  - Evidence: `provision.go` returns down on the first failed store (the `storeToolchain` error branch in the streams loop) and on a failed `installer.install` of the combined package list. `connection.go:220-227` goes down on any open failure.

- **F2 — LOW, design.** Location: `internal/gatecli/farmchoice.go` `farmDependencies`, the frame-cap branch.
  - The extra languages' dependencies count toward `MaxFrameBytes`. When they push the request over the cap, the run cannot go to the farm at all, against the "left out with a warning" behaviour the change describes for extras.
  - The message prints `len(dependencies)` with the hub's language name, which misreports the count as the hub language's.
  - Evidence: `farmchoice.go` farmDependencies, the cap check after the extras loop.

- **F3 — LOW, design.** Location: `internal/gatecli/farmchoice.go` `farmDependencies` and `internal/gatecli/farm.go` `farmExtraToolchains`.
  - A repeated language in `gate.farm.toolchains`, such as `[dotnet, dotnet]`, is neither rejected nor collapsed to one entry.
  - The NuGet dependencies are appended twice, the farm reports both copies missing, and `packageArchive` walks each package directory twice. The dependency tar stream then holds every file twice.
  - The farm's `writeEntry` opens with `O_CREATE|O_EXCL`, so the repeated entry fails `layOutTree` ("keep the dotnet dependencies"), and every farm run of that hub gets no verdict.
  - Evidence: `internal/farmserve/unpack.go:95` (the `O_EXCL` open in `writeEntry`); `farmchoice.go`, which appends `found` for each name with no check for a name already seen.

- **F4 — NIT, design.** Location: `internal/farmserve/provision.go` `machine.provision`.
  - A stream with a nil spool takes the `continue` branch, so its staging directory is never removed. The doc says "Each stream's staging directory is removed before it returns".
  - Only the test shape `[]toolchainStream{{staging: staging}}` in `update_test.go` can reach this path. `beginProvision` always opens a spool.

Tool calls:
1. `DependencyArchive.Write` and farmserve's `receiveDependencies`: to check whether an empty stream is written as 0 bytes and how a stream is staged. The manifest lacked both.
2. `unpackFiles`, create flags, by grep: to check how a repeated tar entry is handled. Not in the manifest; the grep returned nothing.
3. Location of `unpackFiles` and its create calls: repeated the search after call 2 came back empty.
4. `unpack.go` function list and `O_EXCL` open: confirmed that `writeEntry` refuses a file that already exists.

No throwaway repository was created.
