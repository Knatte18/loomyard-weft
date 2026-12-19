```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fix carried out as written (F2 choice (a), F4).

**MEDIUM**: `runHandOver`, the new `reader.network = req.Context` (`internal/fabricengine/handover.go`). F2's choice (a) gates the individual calls but takes no admission, so a pause can now hold an in-process pass while it holds the run's teardown lock.
- `runHandOver` takes the teardown write lock in `PhaseUnderLock` (`handover.go`, `handOverRead.lock`), then makes its pushes and fetches under it.
- The `AdmitContext` contract (`internal/pauserecord/hold.go:527-529`) says a caller that takes a lock other processes wait on, and makes network calls under it, is admitted before it takes the lock, so a pause never holds it while it holds the lock.
- Before the fix, the in-process pass's hand-over was ungated and could not be held this way.
- Concrete case: the run is paused and the pass's `HandOver` waits at the gate under the lock. A push or removal of that pair, or the dobby's ungated catch-up handing over the same slug, waits `StatusPushLockWait` and fails with `ErrPairPushRunning`.
- A change that meets the contract: `pauserecord.AdmitContext` on `req.Context` (Background when nil) in `runHandOver`, before `runRule`, with the release deferred. The reviewer left this as "unverified: whether `HandOverTips` takes a process-wide `pauserecord.Admit` that would also need `AdmitContext`". It takes none.
- The change description's design bullet "The fabric verbs need the context only at their entry admission" is also untrue of `HandOverTips` as it stands. The same change makes it true.
- A process of its own already waits under this lock at the installed gate. The admission would cover that too.

F4: no findings.

Tool calls:
1. One grep: the doc comment of `AdmitContext` in `pauserecord/hold.go`, any admission rule in the `PATTERN` files, and the users of `TeardownLockPath`. My context held only grep hits for the admission sites, not the contract.

No throwaway repositories created.
