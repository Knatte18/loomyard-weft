```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's own proposals that this fix round carried out.

1. **LOW**: the rewritten respawn-safety text in the `Call` doc (`internal/battenshed/innerrun.go`, F1) and the new sentence in the `InnerRunDeps.Spawn` doc (`internal/battenshed/deps.go`, F3) rest the safety argument on the Go driver lock alone, which does not hold for an `llm`-driven child.
   - **Changed text:** "Re-spawning a running child with neither is safe, because only one driver can hold the driver lock … Whichever of the two loses the lock refuses at once and exits, so at most one drives the run." In `deps.go`: "A driver that holds no driver lock yet may get a second driver process started, and the one that loses the lock exits."
   - **Case:** an `llm` driver is a strand running `lym shed step` and never takes the driver lock. The `mustSpawnDriver` doc in `internal/loomcli/bootstrap.go` calls that lock "the Go driver's liveness" and says each signal "is blind to exactly the driver kind the other sees". Read literally, the `deps.go` sentence covers every live `llm` driver, since it "holds no driver lock yet": it may get a second process, and one of the two exits on losing the lock. Neither happens. The bootstrap launches nothing beside a live driver strand.
   - **What was lost:** the old `Call` text ("the bootstrap it runs is idempotent against a live driver") covered that protection. The new reason drops it.
   - **Possible fix:** say the bootstrap launches nothing beside a live driver strand or a lock holder it sees, and limit the second-process and lock-loser sentences to a Go driver that has not yet taken its driver lock.

I built no failing case for the changes from F2, F4, F5, F6 or F7. For F6, the new row still catches a confirmation recorded for a late driver, and the deleted test's second `Call` is covered by the `HeldDriverLockIsAdopted` row.

Further tool calls: none.
