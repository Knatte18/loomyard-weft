```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the F1 fix covers every member of the finding's set (sites that can hold one lock of a push/write pair while blocking on the other, plus the tests and text tied to them).

Unchecked findings: none. F1 is the only finding, and I checked it.

Coverage:
- **Board:** covered. `pullLocked` now never holds one lock while blocking on the other, and `retryBoltPush` only tries the write lock. The grep showed no other fabricengine site taking `lym-push.lock` on the board, apart from `originreconcilemoves.go`, which only tries.
- **Weft:** the two sites F1 names are covered. One push-then-blocking-write path remains outside them (below).
- **Tests and comments:** nothing still refers to the renamed weft test, and I found no Go comment that still states a push-then-write order for a pull. `bolt.go:134` describes the retry and is still right.

Findings:

1. **LOW**
   - **Changed text:** `_lym/landing/summary.md`, the weft-replay bullet ("`HoldPairPushLock`'s caller commits status records under a held push lock, so the two paths can no longer each hold one lock and wait on the other"), and the new design-decision bullet about processes built before this change.
   - **Summary:** The text leaves out that the `HoldPairPushLock` path still takes push then blocking write, so it can still deadlock against an old-build weft replay.
   - **Evidence:**
     - `internal/loomcli/landingdeps.go:1105-1111` holds the pair's push lock and calls `commitRunStatus`.
     - That goes through `CommitAnchoredPaths` to `lock.AcquireWriteLock` on `weft.write.lock` (`internal/fabricengine/commitweftpaths.go:54`), which has no timeout.
     - The base `lockWeftForReplay` takes the write lock and then waits on `fabric.push.lock`.
     - This hazard already existed between two base-build processes, so the fix did not introduce it. The statement is true only when both processes run this tree.
     - F1's fix asked that the new side be unable to deadlock against either order, and F1 names only `pullLocked` and `lockWeftForReplay`.
     - One clause in the summary saying so would be enough. Changing `recordHeldLanding` is the alternative.

Tool calls (4):
- Grep for push-lock takers across `internal` and `cmd`: my context held only the earlier lock-API grep, not the helper and constant users.
- Read `takeoverwrite.go` around line 291, `commitRunStatus` and `PushLockPath`: those bodies were not in context.
- Grep for the old test name and lock-order wording, plus the lock calls in `takeoverwrite.go`: the earlier search did not cover the renamed test or `contracts` and `_lym/landing`.
- Grep `CommitAnchoredPaths` and its lock acquire: needed to confirm that `commitRunStatus` blocks on the write lock.
