---
round: 3
focus:
  - "Old account keys: the record must let a machine file that still holds the old `accounts` list or `account_pins` launch with a warning and never refuse. Check D4, the Constraints on the machine layer, the D4 criterion, Open risks and the support log's Q11 agree with that. Check the mechanism works against `internal/configengine/layers.go` `ValidateMachine`, `readLayers` and `retiredCovering`, and that `lym config claude --layer machine --set` still succeeds while the old keys remain (`internal/configengine/set.go` `setEntries` validates the merged file)."
  - "Registration at launch: a worktree whose row names an account the hub's list no longer holds. Check D5, D6 and their criteria say what a launch does for a fixed row and for an `auto` row, so no worktree runs under an unregistered account."
  - "Usage-limit wait against a caller's deadline: `internal/sheddriver/tackler.go` records `Deadline: now.Add(settings.Timeout)`, extends it only for hub pause time, and stops the strand with CauseTimeout once the marker deadline has passed on re-entry. Check D9 states what a bounded caller does during a fixed account's usage-limit wait and that a criterion pins it."
---

Round 3 reviews the fixes to the three BLOCKING design findings of round 2.
