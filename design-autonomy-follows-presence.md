# Autonomy level follows whether the operator is at the machine

`autonomy-follows-presence` · Note · feature, orch

## Seen

On 2026-12-11 the operator sat at the machine while the loomyard hub's `beam.autonomy` was full.
Halts would have fitted then: the operator was there to make and release tasks.
Full is meant for when the operator is away, and the level was not changed back when they returned.

## Idea

lym helps the level follow the operator's presence: `halts` while the operator is at the machine, `full` while away.
This could be a suggestion in the orch or on reed's status bar, or a switch the operator turns on.
lym already sees presence through Slack presence and through operator input in the orch pane.
