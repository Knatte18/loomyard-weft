```yaml
lens: fix-code-consistency
outcome: reported
```

Lens: fix-code-consistency. Every finding's set was checked.

- **LOW**: the `PushLockWait` doc in `internal/boardengine/config.go:53-54` is now stale. It reads "PushLockWait is how long the board's background pusher waits for the board's push lock before it leaves its push owed". After the fix, the same wait also bounds the board write lock (`sync.go:108`, where `commitDirty` gets `lockWait`), so the doc understates what the field bounds.
- **LOW**: the bounded-wait bullet under `## The change` in `_lym/landing/summary.md` was not updated. It still reads "The board pusher's wait for the board's push lock is bounded… so a stuck holder of `board.push.lock` cannot hold it off for good." Only the `## Design decisions` line and `## Tests` were changed, so the summary's description of what changed leaves out that the write-lock wait is now bounded too.

Sibling callers: `commitDirty` has one caller, the `syncBoard` step closure, and it was updated. `Sync` still passes `LockWaitUnbounded`, which keeps the blocking write lock as the review requires.

No throwaway repositories created.

Tool calls:
1. grep of `commitDirty`, `PushLockWait` and "write lock" across `boardengine` and `runpusher`: to find sibling docs and callers my context did not show.
2. grep of `AcquireWriteLockWithin` in `boardengine` and the `events.go` function list: to check whether a twin bounded write-lock helper already existed.
