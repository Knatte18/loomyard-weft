```yaml
lens: fix-code-correctness
outcome: reported
```

Checked the fix change set for code correctness. One LOW finding.

**LOW:** `internal/battenshed/innerrun.go`, `Call` doc, the replaced lines "Re-spawning a running child with neither is safe, because only one driver can hold the driver lock. … at most one drives the run."
- The reason given covers only the Go driver. The llm arm takes no driver lock: `mustSpawnDriver`'s doc in `internal/loomcli/bootstrap.go` says "A live loom driver session between two `lym shed step` invocations holds no run lock", and the driver lock is "the Go driver's liveness".
- What keeps a respawn from stacking an llm driver is the bootstrap's own check of the driver strand and locks (`mustSpawnDriver`). The old sentence covered that ("idempotent against a live driver"), and the new text drops it.
- A sentence saying the bootstrap launches nothing beside a driver strand or held lock it sees, followed by the lockless Go driver case, would hold for both arms.

No other findings:
- **Cancel check in the late-driver branch:** with a cancelled context after a starting refusal, the respawn count has already been updated and the deferred `saveMemory` persists it, then `Call` returns the cancel error. With a live context it yields as before.
- **`driverStartingRefusal`:** the message and `kind` are the same as the old inline ones. Its one caller in `start.go` passes both to `output.ErrFields`.
- **New table row:** it fails when the sentinel is treated as a hard error (the parent's red check showed this). Removing only the `if driverStarting { … return Yield }` block would likely leave it passing, because a running status also ends in a Yield. The deleted test's first call read a running status after the spawn too, so no coverage was lost.
- **`driver_starting` assertion:** it failed with the kind swapped (parent's red check).
- **Deleted test's second call:** `HeldDriverLockIsAdopted` covers it.
- **`paths.go`, `deps.go`, `doc.go` and `overview.md` text:** it agrees with the code shown, including `resume.go` spawning without a handshake.

Tool calls: none.
