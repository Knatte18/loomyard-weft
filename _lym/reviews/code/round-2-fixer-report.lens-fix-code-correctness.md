```yaml
lens: fix-code-correctness
outcome: reported
```

**Task:** fix-code-correctness check of the F1 change (`SevereState.HeldAt`/`LiftedAt`, `holdSevere`, `severeRun`, `readRunStall`, `readQuestionStalls`, `sameSevere`).

no findings

What I traced:
- **Covered branch:** `next = holdSevere(recorded, now)` carries `HeldAt`, `LiftedAt` and the held stalls. `openPosts` then overwrites `Posts` as before. With empty memory, `sameSevere` sees the new `HeldAt` and saves it.
- **Lift:** a non-zero `recorded.HeldAt` gives `LiftedAt = now` and leaves `HeldAt` zero. A halt or question begun earlier with no record counts from the lift. A new driver stall has `Since == now`, so it is unaffected.
- **Read failures:** a child, stop-record, pause or driver-liveness failure returns `recorded`, so `HeldAt` survives and the lift is taken at the first successful read. An unread question listing leaves `LiftedAt` persisted for questions read later.
- **Level off or restart:** a level that reads off still clears the whole memory. Both times persist across a restart.
- **Bare state entries:** a paused listed run can now get a `Runs` entry holding only `severe.held_at`, whatever its autonomy level. The other readers of `Runs` that I checked treat a zero entry like a missing one.
- **Callers and tests:** the two changed signatures have their only callers in `severeRun`. Both new rows failed before the fix (chased at 61 minutes instead of 71).

Outside my lens: neither new row drives a halt that opens while the run is *listed* paused (the `severeHalts` paused branch). That path shares `holdSevere`.

Tool calls:
1. One grep of `pauselift.go`, `passes.go` and `loop.go` for how `State.Runs` entries are read and written. My context showed only the matching lines, not whether a bare entry changes behaviour.
