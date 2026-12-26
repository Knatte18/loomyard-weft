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
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The proposed rule takes now as the order's time in every clean-up until the root is once idle, so a busy root was emptied hourly. Now only a clean-up with no run beside it takes now; one beside a run keeps the order's own time."
  - id: F7
    disposition: fixed
  - id: F8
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
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
---

# Fixer report, round 1

## Changes

- **F1:** `diskRoot.clean` takes a reader of the oldest grant, and `removeUnused` asks it before each removal.
  A run seen at any point of a clean-up leaves the order open.
- **F2:** `markDependenciesUsed` marks every wanted dependency, and `installFile` marks a file the cache holds.
- **F3:** the Go module marking builds fixed file names in place of a glob.
- **F4:** `runDir.remove` and `emptyDir` remove read-only directories, except under a separate identity.
- **F5:** `removePeer` renames the peer's directories aside under the lock and removes them after it.
  `pruneRevokedPeers` removes what a failed removal left aside.
- **F6:** fixed differently, see the reason above.
- **F7:** `listCaches` passes over a peer it cannot list and counts what that peer holds.
- **F8:** `queueLease` logs a request that names no storage, and the package doc says so.
- **F10:** a grant marks the wheels a Python marker lists, a removal keeps a part used too lately,
  and a kept part is not counted as freed.
- **F11:** `answerLease` releases a disk grant the machine no longer allows and queues the request again.
- **F12:** `pruneIdentities` keeps the identity of a peer any root still lists, and removes none without a disk root.
- **F13:** `giveBack` reports whether it listed the root.
- **F14:** `orders` returns the order's time in UTC.
- **F16, F17:** docs, help text and refusal wording.
- **F18:** the note's wording and its test.
- **F19:** the local variable is `ramRoot` again.

## Red checks

Each was run with the covered code broken, showed the failure below, and passed again once restored.

- `TestACleanUpOfTheDiskRoot...`, row `ARunGrantedWhileTheCleanUpWorks...`: removed everything.
- Same test, row `AnOrderGivenToARunningServer...`: removed only the day-old file.
- Same test, row `AnOrderGivenBesideARun...`: removed everything.
- Same test, rows `APeerThatCannotBeListedStillCounts` and `ATrimPassesOverAPeerItCannotList`:
  3 MB counted in place of 5 with the peer's bytes left out, and nothing removed with the listing failing whole.
- `TestMarkDependenciesUsedMarksWhatTheCacheHoldsOfEach`: its rows failed with marking cut short,
  the wheel row without the wheel marking,
  and `AGoModuleWhoseNameOpensABracket` panicked with the glob restored.
- `TestCargoLockCacheItemsAndMarking`: the named crate's time did not advance.
- `TestReceiveDependencies/AFileTheCacheHoldsIsKept`: the held file's time did not advance.
- `TestFarmTierRun`: failed with the old note.

No test covers F4, F5, F8, F11, F12, F13, F14, the kept part of F10, the run that ends during a clean-up,
or the removal of leftovers set aside.

## Self-check

- fix-code-consistency, LOW, `answerLease` doc leaves out the queue-again case: fixed.
- fix-code-consistency, LOW, texts and freed bytes still take every listed part as removed: fixed.
- fix-code-consistency, LOW, a failed removal of a set-aside directory is not retried: fixed.
- fix-proposal, LOW, F6 empties a busy root at every clean-up: fixed.
- fix-code-correctness, LOW, a run granted and ended within one clean-up closes the order: fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
