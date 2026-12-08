---
verdict: APPROVED
findings:
  - id: F11
    carries: F2
    severity: MEDIUM
    class: decision
    location: internal/dobbyengine/loop.go:733
    summary: The board entry asks for an event-driven dobby loop and a CPU profile, and the diff instead makes each probe tick's object reads cheaper through a shared go-git object store; the record's ruling parent-98a71c accepts that, but no entry added to the record carries the call
    fix: "Leave the code in place and defer this finding to the run's parent, who already ruled on it in parent-98a71c (\"The shared go-git object store is this task's answer\"). The two choices stay the parent's: accept the shared object store as the task's answer, with the after measurement and any event-driven probe tick filed as board notes, or send the run back to build the event-driven loop in internal/dobbyengine/loop.go, whose probeDue at line 733 is set on time alone."
prior:
  - id: F1
    status: resolved
    answer: "syncPacks now calls Reindex before every build and again when HasEncodedObject(ZeroHash) fails with anything but not-found, leaves indexed false and returns the error; the next call starts from Reindex, so a partial map that go-git's requireIndex left, in syncPacks or inside a read, is never trusted by a later read."
  - id: F2
    status: open
    answer: "Ruling parent-98a71c settles it, but the record lists no added entry whose title the round checks accept, so it is carried as F11 for the parent."
  - id: F3
    status: resolved
    answer: "The step 'a read is retried when its object was packed while it ran' commits, repacks and prunes inside the closure's first attempt, so CommitObject misses both the index and the loose store and returns plumbing.ErrObjectNotFound; only the retry resolves it, and the step also asserts reindexCount 1."
  - id: F4
    status: resolved
    answer: The summary now claims only the once-per-pack-set decode, pins it to TestLinkedWorktree_Parity, and states that the effect on the dobby's CPU is not measured.
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
    answer: The summary's store-lifetime bullet now names the object cache of up to 96 MiB per repository for the process's life, matching cache.DefaultMaxSize in go-git v5.19.1.
  - id: F9
    status: resolved
    answer: "readGoGit runs the read over a failed sync and returns its result only when it succeeded without setting lookedUp; every wrapped lookup (EncodedObject, EncodedObjectSize, HasEncodedObject, IterEncodedObjects) sets it, and the one unwrapped read path, HashesWithPrefix, has its error swallowed by go-git's expandPartialHash and is always followed by a wrapped CommitObject or an error."
  - id: F10
    status: resolved
---

### [MEDIUM] The parent's call on the shared store over an event-driven loop is held

**Location:** internal/dobbyengine/loop.go:733
**Issue:** This carries F2.
The board entry asks for an event-driven loop and a CPU profile, and the diff makes each tick's object reads cheaper instead.
Ruling parent-98a71c accepts that, but the record holds no added entry for it, so the finding stays with the parent.

This incremental round raises no new finding: nothing it turned up is `BLOCKING`, and an incremental round raises a new finding only at that severity.

The package's tests pass through `lym gate test ./internal/gitrepo --tier 1`: 382 passed, 0 failed.

## The focus entries

- **`syncPacks` over a failed build.**
  go-git's `requireIndex` sets `s.index` to a non-nil map before it loads any `.idx` and returns on the first failure, so a failed build leaves a partial index that it trusts.
  `syncPacks` drops that map on failure, and it drops it again before each build, since the build itself may run inside a read.
  It leaves `indexed` false, so the next `readGoGit` builds the index again.
- **`readGoGit` over a failed build.**
  A read that succeeds without a wrapped lookup is returned.
  Any read that failed, or that looked up an object, returns the sync error, never `plumbing.ErrObjectNotFound`, so callers such as `PresentTrees` and `CommitContains`, which map not-found to absence, see an error.
  `SHAExists` folds every error into false by its documented contract, so there it is not told apart from absence, and that is not a defect.
  No `readGoGit` closure in a production file calls another `Repo` method, so the now non-reentrant per-repository mutex cannot self-deadlock.
- **The retry test.**
  Removing the not-found retry fails the mid-read step: the commit is in neither the index built before the read nor the loose store after `prune-packed`.
- **The summary's claims.**
  The once-per-pack-set decode, the 96 MiB cache per kept store and the unmeasured CPU effect all match the code.
  The before figures are framed as motivation, and ruling parent-98a71c accepts them as the measured cost.

## Conflict between the rubric and the prior-findings rule

F2 is held by the parent.
The prior-findings rule resolves a held finding only by quoting an added entry's title, and the record lists none.
The rubric says a finding that a `## Rulings` entry settles is not raised again, and ruling parent-98a71c settles F2 by name.
The round checks refuse a resolution that quotes the ruling, so F2 is carried open as F11, a `decision` finding deferred to the parent, which the ruling already answers.

## Rejected

- Not raised, because it is no `BLOCKING` finding in an incremental round, but worth the parent's attention.
  The step "a broken pack index fails object reads and is not kept" in `internal/gitrepo/gogit_test.go` does not pin what its name says.
  It writes the 6-byte `broken` over the `.idx` and later restores the original bytes.
  That changes the file's size, so the fingerprint changes and any code, including the pre-fix code that kept a failed build, rebuilds on restore and passes.
  Its first check accepts any error, so a regression that reports the read's not-found instead of the index error passes too.
  A corruption of the same length, such as overwriting the header's magic bytes, together with an assertion that the error is not `plumbing.ErrObjectNotFound`, would pin both.
- Not raised, at LOW: the `forcePackIndexFreeze` comment in `internal/gitrepo/parity_test.go` says a later read resolves the packed object "only because" `readGoGit` rebuilds before the read.
  The not-found retry resolves the same shape, so the `RepackBetweenCommitAndRead` rows keep passing without the pre-read rebuild.
  Only the deleted-pack step of `TestGoGit_StandaloneRepo` pins that rebuild, since there a stale index points at a missing pack and fails with an error that is not not-found.
