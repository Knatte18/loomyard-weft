# Keep machine and local config values out of the hub event record

The hub event record is committed to the Bolt repository and pushed, and that repository may be public.
Config-change events carried each changed key's old and new value whatever the layer,
so a value from the machine or local layer, which is never committed, could reach the pushed record.

## What changes

- `hubevents.ConfigChangeDrafts` words an event of the machine or local layer as
  `<module>.<key> changed in the <layer> layer; its value is not recorded`.
  Events of the tracked layers keep their old and new values.
- When a machine or local layer file does not parse as YAML, its event leaves out the parse error, since a YAML error may quote a value.
- Both writers, `lym config` and `hubreconcile`'s walk, go through this one function, so both are covered.
- The `hubevents` package doc and `pattern/PATTERN-hub-events.md` state the rule.

## Design decisions

- The rule lives in the one function that words config events, not at each caller, so a new writer cannot forget it.
- The signature keeps its `layer string` parameter; the function compares it with the `configengine` layer constants.

## Tests

`TestConfigChangeDraftsWithholdUntrackedLayerValues` in `internal/hubevents/configchange_test.go` is a table test over the four cases:
a worktree-layer change that shows its values, a local and a machine-layer change that show none,
and an unreadable local-layer file whose event quotes no parse error.
The withheld-value rows fail on the code before this change.

## Merge danger

**Door:** two-way
**Blast radius:** hubevents
