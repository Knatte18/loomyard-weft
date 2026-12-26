```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1–F5 change set.

Sets left unchecked: none.

**LOW: the change description does not mention the F3 production fix**
- Changed text: `lymnet/internal/filelock/filelock.go`, `AcquireWithin` (commit 33d92c454), against `_lym/landing/summary.md`, section "Faults in production code".
- The summary opens with "Two of the causes are faults in production code." Its lock bullet names only `AcquireWriteWithin` in `internal/lock/oslock`.
- The change set now also alters the network module's bounded acquire, whose callers are `lymnet/farmlisten/run.go:91` and `lymnet/farmserve/entry.go:133`. A reader of the description would not learn that `lymnet` production behaviour changed.
- No listed test traces to this fault, so it belongs as a sentence in the lock bullet, not as another cause in the count. An edit there needs `lym loom validate-description`.

The other sets agree with the fix:
- **F1:** the F3, F4 and F5 commits carry the `Root-Cause:` trailers the finding asked for.
- **F2:** the comment above the expectation still holds.
- **F3 and F4:** `lock.AcquireWriteLockWithin`, `oslock.AcquireWriteWithin` and `filelock.AcquireWithin` now state the same guarantee. The only `TryLockContext` calls are in the latter two, and both try the lock first.
- **F5:** `blockFor` has one call site. The other blocking helper, `blockCalls`, is called after `r.start`, so it already releases before the holder stops.

Outside the change set: `kwinplace.acquireWithin` races its first attempt against a timer, so a very short bound could in principle report a free lock as busy. The fix neither touched it nor made it worse, so it is not a finding.

Tool calls (4 of 6):
- grep of `blockFor` and `blockCalls` sites in `internal/slackengine`: my context showed only the one subtest and the helper.
- grep of bounded-acquire functions and callers: my context held only the `TryLockContext` hits.
- grep of zero-wait wording in code and docs, plus one read of `kwinplace.acquireWithin` and `acquireTeardownShared`: these other acquire loops and their docs were not in context.
- grep of the `kwinplace` lock bounds: needed to judge whether that loop belongs to the F3 set.

No throwaway repository was created.
