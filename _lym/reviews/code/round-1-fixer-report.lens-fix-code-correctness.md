```yaml
lens: fix-code-correctness
outcome: reported
```

No findings of BLOCKING or MEDIUM severity. Two LOW findings.

**LOW 1: `MakeOffer` writes a pending store and makes a key before it refuses an invalid offer.**
- **Changed text:** `lymnet/peerengine/offer.go` `MakeOffer`, which now calls `ensureUnmarkedKey` (`pending.go`) before `BuildOffer`.
- **Defect:** `BuildOffer` used to refuse a bad package name before any key was made. Now `ensureUnmarkedKey` has already run `records.UpdateJSON` on the pending store and `ensurePeerKey` by then. A refused `lym peer offer` therefore leaves a key file and a pending store behind, and the store is written even on a machine that never ran discovery. `unmarkKey` was written to avoid exactly that: it returns before writing when no mark exists, and its comment says a machine that never ran discovery keeps no pending store.
- **Not shown:** whether `records.UpdateJSON` writes the file when the closure changes nothing, which I did not read. Tests in `peerengine` and `peerservice` passed, but I found no test that asserts the store is absent.
- **Evidence:** `offer.go` `MakeOffer` (new order); `pending.go:184-198` `unmarkKey`, which `record.go:278` still uses.

**LOW 2: F7's concurrency fix has no test.**
- **Changed text:** `lymnet/peerengine/pending.go` `ensureUnmarkedKey`.
- **Defect:** the window F7 names is closed by holding the pending lock around the key creation and the mark removal. The existing `PastTheCapOnMarksTheOldestUnusedKeyGoes` row passes for the sequential case under both the old and the new code, so nothing fails if the lock hold is undone. The review itself listed this as unverified, and I found no test for it.

Checked and sound:
- **F4:** every other `tailnet.Status` built in non-test code or test helpers carries a non-zero `UserID`: `farmserve/peerservice.go:236` sets `UserID: 1`, and `discovery_test.go` passes 7. The new row fails with both guards removed, per the fixer's red-check.
- **F5:** the pattern change matches `peerengine`'s `packageNamePattern` exactly.
- **F6:** `ValidPackageNames` uses the same pattern as `checkPackages`. `warnOnce` accepts a nil error. The new integration step fails with the filter disabled, per the fixer's red-check.

Calls made:
1. `grep` for `tailnet.Node{` and `tailnet.Status{` constructions and `PendingPath()` uses. My context did not show other producers of `Status` that F4's guard could break.

No throwaway repositories created.
