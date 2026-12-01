```yaml
lens: fix-way-forward
outcome: reported
```

The fork checked the ways forward the fix added and found 1 MEDIUM and 1 LOW.

**1. MEDIUM.** The remote-refs lock's test cannot be run as D7 now writes it.
- Changed text: D7's lock bullet, "Each test holds the lock through its holder, starts the verb, waits until a lock-wait test hook shows the verb blocked on the lock after its pre-lock phase", and the new D7 criterion "one tier1 test per lock D7 names".
- Evidence: the only lock-wait hook is `lockWaitHook`, which only `acquireHookedLock` calls (`internal/fabricengine/merge.go:27-44`). Its call sites are:
  - `merge.go:186`, the weft write lock of a merge verb;
  - `pull.go:726`, pull's wait path;
  - `pushclassified.go:1132`, the push lock path.
- `gitrepo`'s `HoldRemoteRefs` calls plain `lock.AcquireWriteLock` and fires no hook (`internal/gitrepo/remoterefslock.go:29-45`).
- So no exported test hook can show a verb blocked on the remote-refs lock, and that test can only order the competing write by timing.
- The record needs one of three things: name a new hook in `internal/gitrepo` as part of the work, drop the remote-refs lock from the named list, or name another way to order that test.
- Not verified: the records write lock's test needs a verb that takes that lock through the hooked path. Merge does. Whether a records commit does was not checked. Also not checked: whether `pushclassified.go:1132`'s `pushLockPath` is the same file `HoldPairPushLock` takes (`weftPushLockFile`).

**2. LOW.** The detached-child rule says when to read the count but not how a test knows the children have exited.
- Changed text: D1, "A verb call's count is read once every detached child it started has exited", and the D1 table row "the git processes of a detached child the call starts count toward that call".
- Evidence: `internal/fabricengine` exports no general way to wait for a verb's detached children. The only test seams are teardown-specific, such as `SetTeardownChildEndsForTest` and `SetTeardownHooksForTest` at `export_test.go:1006` and `1020`, and nothing covers a push child such as `SpawnPairPush`.
- The step can still be done: trace2 event files record an exit event per process, so a test can wait until every process started in the call's directory has one. The record should name that method, or another, so the plan writer does not have to invent it.

The fork created no throwaway repository.

Tool calls beyond what the context already held:
- `merge.go:25-50` and `export_test.go:1060-1100`: which locks fire the lock-wait hook. The context showed only the name `AwaitLockWaitForTest`.
- `merge.go` hook and helper, `recordsgit.go` `HoldRecordsWriteLock`, `pushanchored.go` `HoldPairPushLock`, `remoterefslock.go` `HoldRemoteRefs`: whether each holder's lock path fires the hook. The context lacked their bodies.
- Callers of `acquireHookedLock` and `acquireWeftWriteLock`, and any hook in `remoterefslock.go`: which verbs reach the hook. The context lacked the call sites.
- Exported child, teardown and spawn helpers in `internal/fabricengine`: whether a test can wait for detached children. The context lacked that list.
