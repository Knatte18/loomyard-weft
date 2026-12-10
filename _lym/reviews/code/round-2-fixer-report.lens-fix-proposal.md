```yaml
lens: fix-proposal
outcome: reported
```

Lens: fix-proposal. I challenged F1's proposal: bound the board write lock in `commitDirty` and report a timeout as `fabricengine.ErrPushLockBusy`.

**Sets left unchecked:** none. F1 is the only finding the fixer fixed as proposed.

**Findings**

1. LOW. The sentinel's own doc is now stale.
   - **Changed text:** `internal/boardengine/sync.go:166`, `fmt.Errorf("%w: board write lock %s is still held after %s", fabricengine.ErrPushLockBusy, ...)`.
   - **Summary:** the proposal reuses `ErrPushLockBusy` for a held board write lock. The sentinel's doc still limits it to the push lock, so its contract no longer matches what wraps it.
   - **Evidence:** `internal/fabricengine/pushanchored.go:26` reads "ErrPushLockBusy is wrapped by the error a bounded push returns when the push lock is still held once its wait ran out."
   - **Breakage:** none. The rendered message reads "fabricengine: push lock busy: board write lock … is still held", which mixes the two locks but names the right one.
   - **Fix:** widen that doc to cover a lock the push step takes, or accept it.

The case I built against the proposal does not break it. It reuses the sentinel, so a caller that branches on it now also sees a write-lock timeout. The non-test callers are:
- `IsPushOwed` treats it as owed, which is the behaviour the fix wants.
- `pushRidingOutBusyLock` in `internal/loomcli/landingdeps.go:677-694` retries on it. It wraps landing pushes, not the board's `PusherSync`, so this fix sends it no new error.

`Sync` still passes `fabriclayout.LockWaitUnbounded`, so `lym board sync` keeps blocking without bound. The bounded wait happens while the push lock is held, which delays other pushers by at most the wait.

No throwaway repositories created.

Tool calls:
- grep for `ErrPushLockBusy` in non-test Go files: my context did not show which callers branch on the sentinel or what its own doc says.
