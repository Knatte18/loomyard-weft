# One away button that both the auto mode and Slack follow

`away-for-auto-and-slack` · Note · feature, slack, orch, reed, dobby

## What is wrong today

- `away` belongs to Slack alone: `lym slack away` needs Slack set up, and only the Slack hook and the dobby's wait reminders read the presence.
- The orch and the autonomy module never learn whether the operator is there.
  At `full` the orch puts the same questions to an operator who is away as to one who is present, and the work waits on the answer.
- While away, the final reply of every turn goes to Slack, so knock-offs drown in status text.
- The bar draws `slack`, `RC`, `away`, then `auto halts full`.
  RC depends on neither neighbour, and it splits slack from away.

## The design

Four separate controls, drawn in this order: `RC`, `slack`, `auto halts full`, `away`.

- **RC**: on or off, independent of the rest.
- **slack**: on or off per orch, whether the orch has a Slack channel.
- **auto**: `halts` or `full`, what may be settled without the operator.
- **away**: whether the operator is at the machine.
  It is one presence for the machine, read by both auto and Slack, and it works without Slack set up.

| | Present | Away |
| --- | --- | --- |
| `full` | The orch may ask in its pane. | The orch asks nothing it may settle itself: it takes the option it would recommend and reports it. Only knock-offs wait. |
| `halts` | As today. | What waits for the operator still waits. |
| slack on | Knock-offs go to Slack, as today. | Slack gets knock-offs, their reminders, and the answer to what the operator asks in Slack. No other turn reply. |

- Away widens no right: a row of the settlement table that reads `operator` stays the operator's.
- A line the operator types in an orch's pane ends away, and a message from the operator in Slack sets it, both as today.
- The orch must learn of a change of presence, and a new or compacted session must know the current one.
- When the operator returns, the orch gives one short report of what it settled and what waits.
