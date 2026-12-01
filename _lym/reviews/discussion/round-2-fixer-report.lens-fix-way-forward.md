```yaml
lens: fix-way-forward
outcome: reported
```

Fix-way-forward lens: checking that each refusal, warning, next step and criterion the fix added can be reached and makes progress.

Ways forward the fix added:
1. D4's warning names `lym config claude --layer machine --unset accounts --unset account_pins`, one `--unset` per held key.
2. D4 criterion: `lym config claude --layer machine --set registered_accounts…` works while the old keys remain.
3. D5's launch refusal of a fixed row whose account is no longer listed reuses D5's ways forward: D10's `set`, `beam.account` in `beam.yaml`, or registering the number.
4. D5 and D6: an `auto` row on a dropped number re-picks per D8.
5. D9: a caller that bounds a run by its own deadline extends it by the usage-limit wait. There is a new criterion for the tackler, the arbiter, and the describe and tidy strands.

Items 1, 2, 4 and 5 hold.
- **Item 1:** `configengine.Unset` removes a retired key like any other, writes nothing for a key the file lacks, and runs no load (`internal/configengine/set.go`, `Unset` doc). The warning names only the keys the file holds, so the command succeeds.
- **Item 2:** `setEntries` checks the merged file through `ValidateMachine`, which skips any key covered by a `CategoryMachine` retired key (`internal/configengine/layers.go:357-361`). The old list and `account_pins` no longer block the write.
- **Item 4:** D8 always ends in a pick or D5's stop naming `claude.registered_accounts`.
- **Item 5:** reachable from the state named. Each caller's deadline check, whether at re-entry or on a tick, is where the extension applies.

Finding:

- **MEDIUM.** Changed text: D5, "Every launch also checks the account its row names against the hub's list. A fixed row whose account the list no longer holds refuses the launch with the same ways forward." Summary: for the prime and a beam, the record does not say whether this row check runs before or after D6's rewrite of the row.
  - If the check runs first, the documented way forward loops. Example: the prime's row says `2`, the operator drops `2` and sets `beam.account: 1` in the prime's `beam.yaml`. The next launch still finds row `2` unlisted and refuses again, naming the `beam.account` step that was already taken. D6's rewrite of a differing fixed row never gets to run.
  - Evidence: D6 says "A fixed value rewrites the worktree's row when it differs". D5's new sentence says "every launch" checks "the account its row names". Neither orders the two steps.
  - Fix: state that in the prime and a beam the check applies to the row after D6's resolution has rewritten it. Equivalently, a launch whose resolution rewrites the row checks the new account, not the old one.

Tool calls:
- Read `internal/configengine/set.go` lines 110-145 (`Unset`): my context held only `setEntries` and `validateOverride`, not `Unset`'s handling of a retired key or a missing key.
