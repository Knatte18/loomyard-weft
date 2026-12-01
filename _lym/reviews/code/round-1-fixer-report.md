---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The fix asked ramRoot.trim to log the same target; it logs bound_mb instead, so the three-quarters formula lives in chooseTrim alone."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposed test row cancels the held request and releases run 1, which runs no trim, since the queue is already empty; the row cancels the held request from inside the trim instead, so the trim's mark is set with an empty queue."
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
---

## Changes

Commits, one per group of findings that share a file:

- F1, F4 (`modules.go`, `connection.go`, `runsession.go`, new `modules_test.go`): `receiveModules` takes the module cache directory and acts through an `os.Root` opened on it.
  `makeOwnedDirs` walks each path component with `root.Lstat`, refuses one that exists and is no directory, and creates a missing one with `root.Mkdir` and `root.Lchown`.
  `installFile` keeps a file the cache holds, and otherwise copies the staged file under a temporary name and renames it into place.
  The proposal's direct `O_EXCL` copy into the final name would leave a part of a large file visible to a concurrent run, which the self-check's proposal lens named, so the copy goes through a temporary name.
  `ownPath` now takes the root.
  `TestReceiveModules` covers a module file installed, a file the cache holds kept, an entry that is no module file, a stream ending short, and a symlink in the module path with its target directory left empty.
  Red-checked, each by breaking the covered line: the `!info.IsDir()` refusal, the `O_EXCL` keep (before the temporary-name copy), the length check and the `IsModuleFile` check each fail their row.
  The keep row and the install row run the temporary-name path now; the keep row passes through the `Lstat` check and the install row through the rename.
- F2, F7, F10 (`scheduler.go`, `scheduler_test.go`): `grant` calls `measure` outside the lock, which reads `pressure()` only when the head's slots are free and the scheduler neither drains nor trims; `grantHeads` takes the result, and returns `again` when the head needed a measurement that was not taken, so a request that arrives meanwhile is weighed with its own measurement.
  The branch that clears the hold also clears `trimmed` once the queue is empty.
  `fakeRoot` gets `onTrim`, and `TestScheduler` gets a row for a request during a trim and a row for the trim's mark.
  Red-checked: the `trimmed` reset (`len(s.queue) < 0`) fails `ATrimsMarkLastsOnlyForTheQueueItRanFor`; removing the `s.trimming` branch of `weigh` fails `ARequestDuringATrimIsHeldAndStartsNoSecondTrim`.
  Both red-checks ran against the first form of `measure`; the later narrowing changes no assertion.
- F3, F5, F6, F9 (`trim.go`, `trim_test.go`): `chooseTrim` takes the bound in bytes and computes the target itself.
  `moduleCacheItems` leaves each file below the download directory its own item.
  New tests: a `TestChooseTrim` row over the bound and under the target with every row's bound at 80, `TestTrimRemovesEveryKindOfItem`, `TestModuleCacheItemsKeepsEachDownloadedFileAnItem` and `TestRunningBinariesHoldsTheTestProcessExecutable`.
  Red-checked: `trimTargetQuarters = 4` fails two `TestChooseTrim` rows; `os.Remove` for the log fails `TestTrimRemovesEveryKindOfItem`; the `belowDownloads` guard defeated fails `TestModuleCacheItemsKeepsEachDownloadedFileAnItem`; a glob that matches no `/proc` link fails `TestRunningBinariesHoldsTheTestProcessExecutable`.
- F8 (`doc.go`): the package doc names the go.mod and the zip.
- F11 (`farmchoice_test.go`, new): `TestFarmModules` rows for a go.sum that fits and one past `farmwire.MaxFrameBytes`.
  The unverified premise held: an `execution` with only `request.root` set suffices.
  Red-checked: the cap comparison made never true fails the over-the-cap row.
- F12 (`farm_test.go`): `TestFarmStatusNamesTheHoldOfTheFarmsQueue` starts a listener, writes a connected farm and a queue report into its state record, and asserts the `hold` key is present with a hold and absent without.
  The record is written with `state.WriteJSON`, since the listener rewrites it only when a farm connects or its queue changes.
  Red-checked: the hold assignment made unreachable fails the with-hold row.
- F13 (`farmmodules_integration_linux_test.go`): a comment above the first subtest says the subtests share the farm and run in order.
  Not run: it is a tier1 test file and the round ran tier0 only; the change is a comment.

Gate: `lym gate test --tier 0 ./internal/farmserve ./internal/gatecli` passes after the last commit (725 passed, 0 failed).
Every red-check break was restored, and `git diff` showed none of them left before the commits.

## Gate repair

The gate refused the round for seven comment lines in `modules.go`, `scheduler.go`, `trim.go` and `farmmodules_integration_linux_test.go`:
three wrapped at a fixed column and four at or over 120 characters.
Each now breaks at a sentence or clause boundary; no code changed, and the dispositions above stand.
A second gate pass flagged one more wrapped line in the `receiveModules` doc, which is now two sentences of one line each.

## Verify repair

The tier1 `TestFarmRunGetsTheModulesItLacks` ended its farm runs with no result.
`receiveModules` opens the module cache with `os.OpenRoot`, which needs the directory to exist, and a server with no owner creates the shared directories only at a run.
`receiveModules` now creates the cache directory before it opens it.
`TestReceiveModules` gained the row `AModuleCacheThatDoesNotExistIsCreated`, red-checked by disabling the creation: the row failed, and passes with it restored.
The dispositions above stand.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-affected-set: no findings.
- fix-proposal, MEDIUM, F1 `installFile` copying into the final name shows a part of a file to a concurrent run: fixed, by a copy under a temporary name and a rename.
- fix-proposal, LOW, F2 `measure` walks the caches when the head's slots are not free or the scheduler drains or trims: fixed, `measure` skips those and `grantHeads` asks for another measurement when a head needs one.

## Disputed

None.

## Deferred

None.

## Rulings

None.
