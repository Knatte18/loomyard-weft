```yaml
lens: fix-claims
outcome: reported
```

Task: check, through the fix-claims lens, that every claim the fix added or rewrote holds against the code at HEAD.

**MEDIUM: the D4 `gitrepo.New` bullet cites a "further checkout" that is not one.**
- Changed text: "and any further checkout a read opens, such as the prime worktree of pull's owed-tips read".
- The claim came from the reviewer's F10 fix, and the code does not bear it out.
- `primeAheadByOwedTips` opens `gitrepo.New(l.WorktreePath())` on the pull's own code location (`internal/fabricengine/pull.go:878-886`).
- It then asks `IsPrimeWorktree(l)` about that same location. It reads only when the location is itself the prime, so no third checkout is opened.
- The example cites a case the code does not have. The real point is that a second handle on the code side's own checkout must also come from the reader.

**MEDIUM: the D7 remote-refs lock test cannot use the hook the fix names.**
- Changed text: "Each test holds the lock through its holder, starts the verb, waits until a lock-wait test hook shows the verb blocked on the lock after its pre-lock phase".
- The only lock-wait hook is `lockWaitHook`, called from `acquireHookedLock` (`internal/fabricengine/merge.go:27-43`).
- It fires for three locks:
  - the weft write lock (`merge.go:34`)
  - pull's replay wait (`pull.go:726`)
  - the push lock (`pushclassified.go:1132`)
- `gitrepo`'s `HoldRemoteRefs` (`internal/gitrepo/remoterefslock.go:29`) does not go through it.
- So the step cannot be carried out for the remote-refs lock as written. That test needs a hook that does not exist yet, or it has to order the write some other way.

Checked and holding:
- `Repository.Config` against `ConfigScoped` in go-git v5.19.1.
- `Mutations` holds no token.
- `WorktreeTreeID` creates its index directory through `lymtemp.MkdirTemp` and removes it.
- `worktreelist.go`'s files-backend reads live in `dotgit`.
- `refscanner.go` scans command text.
- The reanchor commit is on the records (weft) side.
- Pull installs no hook: only `add.go` and `cloneflow.go` call `InstallPostCheckoutHook`.
- The arithmetic: 20,101 = 12,874 + 2,297 + 4,930; 17,500 + 20,101 + 600 + 1,500 ≈ 39,700; 34,584 − 17,500 = 17,084.
- The exported holders `HoldRecordsWriteLock`, `HoldPairPushLock` and `HoldRemoteRefs` all exist.

I created no throwaway repositories.

Tool calls:
1. `worktreetree.go` and `resetsubpathcheck.go`: how they create and remove temp directories. My context had only the function names.
2. Where `lockWaitHook` is defined and dispatched. My context had only the `AwaitLockWaitForTest` doc.
3. The owed-tips read site and env handling for child processes. My context lacked both.
4. The callers of `acquireHookedLock` and the body of `primeAheadByOwedTips`, to settle the two findings above.
