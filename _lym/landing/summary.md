# hubevents: keep machine and local config values out of the event record

A config write on the machine or local layer no longer copies its old and new value into the hub event record.
The record is `_lym/events/hub-events.jsonl`, which is pushed to a public GitHub repository.
The machine and local layers stay off git, and the local layer is where a value meant to stay on one machine lives.
Until now `ConfigChangeDrafts` wrote every changed key as `key old → new in the <layer> layer`, whatever the layer.
A secret set in the local layer would have reached the pushed record.

## What changes

- `hubevents.ConfigChangeDrafts` words an event of the machine or local layer as `<key> changed in the <layer> layer; its value is not recorded`.
  The event still names the module, key and layer, plus the actor and the `--why`.
- The default and worktree layers are tracked, so their events keep the old and new value as before.
- A layer file that does not parse yields one event naming the module and layer with no key.
  For a tracked layer it still quotes the parse error.
  For the machine and local layers it leaves the error out, since a YAML parse error can quote a value from the file.
- The `configcli` and `hubevents` package docs and `pattern/PATTERN-hub-events.md` state the rule.
  `configcli` no longer promises a value on every layer's event.

## Design decisions

- The untracked layers are told apart by layer name, `LayerMachine` and `LayerLocal` from `configengine`, inside `ConfigChangeDrafts`.
  Every program that records a config rewrite already words its event through that one function, so no caller's code changes.
  The events of both callers, `internal/configcli/events.go` and `internal/hubreconcile/events.go`, read differently now for the machine and local layers.
  A reader of those events that expects a value there no longer finds one.
- The value is dropped when the event is worded, not when it is stored or pushed.
  No later step can leak what the draft never held.

## Tests

`TestConfigChangeDraftsWithholdUntrackedLayerValues` in `internal/hubevents/configchange_test.go` covers four cases.
A worktree-layer change shows both values.
A local-layer and a machine-layer change show neither.
An unparseable local-layer file leaves the parse error out of the event.
It was not run as part of writing this description.

## Merge danger

**Door:** two-way
**Blast radius:** hubevents

The radius is the shared `ConfigChangeDrafts`, so the events written by `configcli` and `hubreconcile` change with it.
