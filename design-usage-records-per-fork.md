# Record each fork transcript apart in the session usage record

`usage-records-per-fork` · Note · enhancement

Depends on: [`cost-report-role-model`](design-cost-report-role-model.md)

## Seen

`RecordSessionUsage` (`internal/shedadapters/sessionusage.go`) tallies every fork transcript into its parent session's one usage record, so no record names a fork.
Lens and check forks run as Claude Code Agent forks inside the reviewer or writer session and carry no lym role,
so `lym report cost` cannot show what the lens and check forks cost apart from the reviewer's main session.

## Idea

The session record gains a `forks` list, one entry per subagent transcript with its model, tokens and `cost_usd`,
and a role such as `<session role>-fork` for a fork and `<session role>-subagent` for a fresh subagent.
The session's top-level totals stay forks-included, so existing reports keep their figures,
and `lym report cost` moves the forks' cost from the main session's role to their own; a record without `forks` counts wholly under its role.
