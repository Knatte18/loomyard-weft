Both failures are fixed and committed. `lym gate test --gate darn-write` passes, and the comment lint is clean.

- `ATentedStrandsForwardToItsHubsUntentedOrchIsDelivered`: the own-hub orch exemption in `internal/creelengine/tenting.go` matched only the exact role `orch`.
  A numbered orch (`orch-2`) of the hub now passes too, for post, reply and forward.
  Cross-hub authority and the other uses of the exact orch name are unchanged.
- `GuardsTheGoal_ATentedStrandsInjectIntoItsHubsUntentedOrchIsRefused`: the row was wrong, not the code.
  A plain strand is refused by the pane-ownership check before the tent rule, so the row never tested the tent rule.
  Its sender is now a tented orch (`orch-2`), which may inject, and the row is renamed to `GuardsTheGoal_ATentedOrchsInjectIntoItsHubsUntentedOrchIsRefused`.
  The assertion is unchanged.

One point to check, left as it was: the decision record describes the orch as running unconfined in the prime,
while the exemption also covers an untented orch of a task worktree in the same hub.
