---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/fabricengine/broadflows_test.go:348
    summary: OriginUnreachable builds its expected local archive tag name with fabriclayout.ArchiveTagName, the formula the code under test uses, so the tag's name is never checked
    fix: "In TestRemove_ArchivesTheRecordsTipAndTearsThePairDown's OriginUnreachable subtest, replace `tag := fabriclayout.ArchiveTagName(slug, recordsTip)` with `tag := wantArchiveTag(slug, recordsTip)`, the test-side literal helper in package fabricengine_test (pairbranch_archive_integration_test.go:26) that the WithRemote subtest already uses at line 317. Keep the fabriclayout import, which the file uses elsewhere. Unverified: that the subtest then fails when the archive tag's name format changes; no run was made."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: The blast radius names fabricengine alone, but the diff also changes gitrepo's HoldRemoteRefs, which every lym fetch, pull and push takes
    fix: "In `_lym/landing/summary.md`'s `## Merge danger` section, change the `**Blast radius:**` line's value from `fabricengine` to `git`, one word covering both changed production paths: fabric's push-lock acquire and gitrepo's remote-refs lock, which all of lym's fetch, pull and push traffic passes through. Leave `**Door:** two-way` as it is."
  - id: F3
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabricengine/merge.go:31
    summary: The lockWaitHook doc comment lists every lock that signals it, a list that goes stale with each new call site, while the diff makes AwaitLockWaitForTest's comment name the group instead
    fix: "In internal/fabricengine/merge.go, replace the second line of the lockWaitHook doc comment, `When set, it is called with a lock's path just before a verb waits to acquire that lock:` together with the following list line, with one line: `When set, it is called with a lock's path just before a verb waits to acquire a lock the package signals its wait on.` Leave the atomic-pointer line as it is."
---

The diff does what the amended entry asks for:

- the lock-wait hook reaches the pair push lock, through `acquirePushLock`, and `gitrepo`'s remote-refs lock;
- one interleaving test per exported holder, with MergeIn as the verb that reads its starts before its lock and again under it;
- a shared rig;
- the add, remove, checkout and detach, and prune and cleanup flows;
- the narrow tests those flows supersede, deleted.

`builderCallCap` equals the measured count: a scan of the package's test files gives 2,005 builder calls at the merge base and 1,975 at HEAD.
The unsupplied-seam test D7 lists already exists as `TestRunRecordVerbs_RefuseAnUnsuppliedSeam`.
It is tier1 and asserts that each verb's refusal names the seam.
It also asserts that refs, heads and mutations stay unchanged, and that Add makes no lock file.
The summary states that it is kept.

### [LOW] OriginUnreachable derives its expected tag name from the code under test

**Location:** `internal/fabricengine/broadflows_test.go:348`

**Issue:** The expected local archive tag is built with `fabriclayout.ArchiveTagName`, the same formula Remove uses, so a wrong tag name passes. The sibling subtest uses the test-side literal `wantArchiveTag`.

### [LOW] The blast radius leaves out the gitrepo change

**Location:** `_lym/landing/summary.md`, `## Merge danger`

**Issue:** `HoldRemoteRefs` now loads a hook before every wait on the remote-refs lock, and that lock covers every lym fetch, pull and push, not only fabricengine's verbs. The change is a nil-pointer load and is safe in production, but the one-word blast radius should still cover what it can break.

### [NIT] The lockWaitHook comment enumerates its consumers

**Location:** `internal/fabricengine/merge.go:31`

**Issue:** The comment lists each lock that signals the hook. This diff had to extend that list, and the next call site will have to extend it again. The diff rewrote `AwaitLockWaitForTest`'s comment to name the group, so the two comments now differ in style.

## Rejected

- Handler candidate: the MergeIn lock test reads its result through `LoadMergeStateForTest` rather than the exported API. Rejected because `MergeAbort` restores the warp side alone (`mergelifecycle.go:139`), so no exported verb shows the recorded `WeftStart`; dropping the record read would lose the weft half of the assertion.
- Handler candidate: the dropped `CheckoutBranch` refusal row of `TestCheckoutDetached`. Rejected because `CheckoutBranch` and `CheckoutDetached` share `checkoutClean` (`detach.go:89-97`), and the detach flow's untracked-file refusal still pins that guard.
- Handler candidate: the global remote-refs hook stays installed for the rest of the test binary's run. Rejected because the setter is installed once under `sync.Once` with an atomic store, and it signals only paths a test registers. Each parallel test's hub has its own common dir, and every test registers its path after its own hold, so no test can release or unblock another's waiter. The existing fabric `lockWaitHook` works the same way.
