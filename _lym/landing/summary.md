# Darn writer prompt: say no test run exists on a hub with no test tier

The darn writer's Step 4 permits one measuring run of `lym gate test --gate darn-write`, to read off a golden value or an external tool's behaviour.
On a hub that declares no test tier that call runs nothing, so the writer had no sanctioned way to run a test and shipped expectations it never ran.
The prompt now tells the writer so, instead of promising a run it cannot keep.

Closes #411

## What changes

- `contracts/stencils/darn/darn-fragment-make-change-gated.md` branches on `{{.measure_call}}` in item 3.
  When a measuring call exists, the item reads as before.
  When it is blank, the item says the hub declares no test tier, so neither exception has a run and no test the writer writes or changes runs before it lands.
  It tells the writer to derive such a value or fact from the tool's own files (source, schema, documentation, test corpus).
  It also has the writer name, in the change description's design decisions, each value or expectation no test run confirmed and the file it came from.
- The two bans that were tied to the measuring run now apply on both branches:
  no tool-behaviour probes from shell processes, and no raw test command, since a raw run can exit 0 with no output when no test ran.
- `Config.MeasureCall` in `internal/gateslot/tiers.go` returns `""` for a hub that declares no tier, after the key is looked up and found valid.
  Before, it returned the `lym gate test --gate <key> -- <args>` form there.
- `DarnTable` in `internal/darnengine/spec.go` no longer refuses an empty `MeasureCall` for a gate-fixed writer; the empty value selects the no-tier text.

## Design decisions

- The prompt is reworded rather than the verb changed.
  `lym gate test --gate darn-write` still reports a run with no tier as it did.
  The issue's optional refusal in the verb is not part of this change.
- A blank `measure_call` is the one signal for "no test tier", so the stencil and `MeasureCall` carry the decision and no new `DarnInputs` field exists.
  `contracts/stencils/markers_test.go` drops `measure_call` from the fragment's required markers, since the marker is now optional.
- The no-tier text puts the cost on the writer's description: unconfirmed expectations are listed with their source, so a reviewer sees what was never run.

## Tests

- `internal/darnengine/spec_test.go` adds a row for a gated writer on a hub with no test tier:
  it carries the no-tier step and the shared no-subagent rule, and names no measuring call.
  The empty-`MeasureCall` refusal row is removed with the refusal.
- The `TestConfig_TierUse` row in `internal/gateslot/config_test.go` pins `MeasureCall` returning `""` for a hub with no tier.
- Reach: the only non-test caller of `MeasureCall` is `internal/loomcli/darnwiring.go`, which feeds the darn writer's table.
  The changed return value and the stencil change therefore reach only the darn writer's prompt, through `gateslot`, `loomcli`, the stencil and `darnengine`.
- Not run by hand: the prompt as the writer sees it on a real tier-less hub.

## Merge danger

**Door:** two-way
**Blast radius:** darnengine
