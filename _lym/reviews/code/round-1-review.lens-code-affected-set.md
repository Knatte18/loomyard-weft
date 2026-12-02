```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I looked for every caller, test, doc and rule it forces, and recorded whether the diff left any of them wrong.

**Per change: the affected set, covered or not**

- **`runRule` now takes a `fieldReader` instead of a `snapshotRead`** (`executor.go`). It is only called inside the package, and every call site in the package is in the diff: the moved verbs pass `x.reader()`, the others wrap their function as `snapshotRead(f)`. No `_test.go` calls `runRule`, `readLocalRefs` or `snapshotReader`. The `doc.go` reader section (lines 741–749) is updated. Covered.
- **`readLocalRefs` became a reader method `localRefs`, and `reconcileReader.read` was removed.** No caller is left outside the diff, and no test names either one. Covered.
- **`snapshotReader{}.read` in `refuseUnsuppliedSeams` was replaced by `readSeams`.** Its one call site is in the diff. Covered.
- **New reader methods `branchTip`, `branchExists` and `filesRefStorage`.** `branchTip` is called from `cleanup.go:191` and `taskbranchdiscard.go:125`. `branchExists` has no caller anywhere: grep finds only its own doc line at `snapshotread.go:211`. Not covered; see finding 1.
- **`localBranchTip` is kept** for `ownerarchive.go:110`, `handover.go:256`, `remoteteardown.go:301` and `remove.go:447`. Those verbs are either out of scope or not ref reads the reader serves. Covered.
- **New `gitrepo.Repo.LocalConfig`.**
  - It runs no git, so `cmd/lym/gitrepoboundary_test.go` `gitrepoPinnedRunBoundMethods` needs no entry; the record's constraint only covers reads that run git.
  - It reads through `readGoGit`, as PATTERN-gitrepo-client-boundary requires.
  - Callers: `recordsgit.go` `appendBranchPushed` and `recordsreads.go` `RecordsBranchHasUpstream`. The latter is reached from `battencli/readopt.go:114`, and its signature and error shape are unchanged.
  - The `gitrepo/doc.go` backend split ("Reads of local objects and refs go through go-git", config listings through git) does not mention a single-key config read now done in process. The statement is not falsified, so this is no finding.
  - Covered.
- **The takeover's teardown-lock acquire now calls `signalLockWait`** (`takeoverwrite.go:139`). `export_test.go` `AwaitLockWaitForTest` doc says "a fabric lock the package signals the wait on", which still holds.
  - The `broadlocks_test.go` header was reworded to "each lock a verb waits on … through its exported holder where it has one".
  - `doc.go:758` still says "The other tests cover … each lock with an exported holder". The new test holds the teardown lock directly with `lock.AcquireWriteLock`, which is not an exported holder. Not covered; see finding 2.
- **`doc.go` lines 751–752** ("Each store's ref storage is probed in process before its local refs are read") still hold. The new probe-once-per-directory cache and the branch-tip reads are described in `snapshotread.go` itself. Covered.
- **PATTERN.md and `pattern/`**: no declared PATTERN changes for this round, and the diff touches neither. Covered.
- **Commit messages and departures**: the range's commits carry no `Pattern-Departure:`, `Root-Cause:` or `Loosened-Check:` trailer, and nothing in the range needs one. Covered.

**Findings**

1. **BLOCKING · design** · `internal/fabricengine/snapshotread.go:211`. The new unexported method `snapshotReader.branchExists` has no caller in production or tests, so no `main` package reaches it. That breaks PATTERN-test-only-code: "every other function is reachable from a `main` package" (`pattern/PATTERN-test-only-code.md:7`). Evidence: grep over `internal/fabricengine` finds only the comment line at `snapshotread.go:211`. The `deadcode` guard in `cmd/lym/testonlycode_linux_test.go` is meant to catch this, but the diff still lands it. Fix: delete `branchExists`, or make a verb's branch-existence read use it.
2. **LOW · consistency** · `internal/fabricengine/doc.go:758`. The test-layout paragraph still says the lock tests cover "each lock with an exported holder". The diff adds `TestTeardownLock_TakeOverMovesOntoTheTipPushedWhileItWaited`, which holds the teardown lock directly, with no exported holder (`broadlocks_test.go:162`). The diff rewords the same claim in the `broadlocks_test.go` header (lines 1–2) but leaves `doc.go` stale. Fix: reword `doc.go:758` to match the new header, e.g. "each lock a verb waits on".

Throwaway repositories created: none.

Tool calls:
1. Grepped the test files, `fabricengine` `doc.go`, `gitrepo` `doc.go`, PATTERN files and `cmd/lym` tests for the changed symbols. The manifest held the definitions, not the tests and docs that name them.
2. Read `fabricengine` `doc.go` 736–770, the head of `gitrepo` `doc.go` and the `export_test.go` lock-wait helper. These are the docs and the test export that describe the reader, the in-process reads and the lock-wait seam, and the manifest did not include them.
3. Grepped for `branchExists` callers and read the test-only-code background's checking mechanism, to confirm the missing caller and the rule it breaks.
