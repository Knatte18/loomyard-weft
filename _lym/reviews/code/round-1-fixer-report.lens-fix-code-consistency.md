```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set.

**Sets left unchecked**
- **F3:** I did not trace whether a hosted pusher reaches the unbounded records write lock sites (`weftWriteLockFile` in `internal/fabricengine`) or the status lock at `internal/pairteardown/followup.go:68`. Both are local locks taken with no context.
- **F8:** I read the sibling docs as grep lines only, and did not trace which of them sit on the pusher's path.

**Findings**

1. **MEDIUM.** Changed text: `_lym/landing/summary.md`, the new bullet under `## Design decisions`, "The sites are `pushledger.Update`, `MarkMilestone` and `List`, the helpers in `internal/state/state.go`, and the Bolt's `acquireWriteLock`".
   - **Summary:** the list reads as complete but leaves out the board's own unbounded write-lock wait.
   - **Evidence:** `acquireBoardWriteLock` in `internal/boardengine/sync.go` calls the context-free `flock.AcquireWriteLock` when `lockWait` is `LockWaitUnbounded`. `boardengine.Sync` passes exactly that to `syncBoard`, which reaches it through `commitDirty`. `internal/boardengine/board.go:191` takes the same write lock the same way.

2. **LOW.** Changed text: the F8 sentence "The end of the context also ends a remote git call that runs under it."
   - **Summary:** sibling docs of context-taking calls on the push and hand-over paths still describe the context as a gate only.
   - **Evidence:**
     - `boardengine.Sync` (`internal/boardengine/sync.go`), which is the board push, speaks only of the pause gate and the wait there.
     - The same gate-only wording appears at `internal/fabricengine/handover.go:388`, `internal/fabricengine/ownerarchive.go:37`, `internal/fabricengine/codetipsettle.go:27` and `:45`, and `internal/pairteardown/handover.go:337`.

3. **LOW.** Changed text: `internal/runpusher/doc.go`, "The cancel ends the holder's wait for its next attempt and its remote git calls. It also ends the holder's unbounded waits for a push lock, ..."
   - **Summary:** the narrowed text dropped the pause gate waits and the backoff between push attempts, which "the holder's waits" used to cover and the cancel still ends.
   - **Evidence:** `_lym/landing/summary.md` under `## What a cancel now ends` lists "the pause gate waits and the backoff between push attempts".

No other disagreement found for F1, F2, F4, F5, F6, F7 or F9.

**Tool calls**
- Grep of `Context` field docs and gate-only wording: my context held only the docs the review named.
- Grep of unbounded and context-taking lock acquires: needed to rerun F3's search.
- Grep of record and hand-over call sites and stale wait and stderr wording: needed for the F1, F2, F4 and F9 sets.
- `sed` and grep of `sync.go`, `board.go` and `pull.go`, then grep for `acquireBoardWriteLock` and `Sync` callers: those files were not in my context.
- Grep of `boardengine` calls from the pusher, with `sed` of `sync.go`: needed to confirm finding 1's path.

I made no throwaway repository. I went over the cap of six further tool calls only if the two halves of the last lookups are counted separately; there were six calls in total.
