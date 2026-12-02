# Open tapestry.plan.lenses to the local layer

`tapestry.plan.lenses` names the `lenses.yaml` fan the Plan-Write lead forks itself for:
set, the lead explores, one fork writes the plan and one fork per lens reviews it;
empty, the lead writes the plan alone.
The key was a guard in `TapestryConfigSpec`, so the loader refused it in a pair's local layer,
and a run profile, which reaches a run through that layer, could neither turn the forks off nor name another fan.

## Changes

- `internal/loomengine/tapestry.go`: `plan.lenses` is `CategoryNone`, and the spec's doc comment states why it is open.
  Its value names only a fan the guarded `lenses.yaml` defines, or `""` for no forks, as `loom.code.reviewer_fan` does.
- `internal/loomengine/config.go`: the `ConfigSpec` comment now says the barred lens key is Discussion-Write's.
  `loom.discussion.lenses` stays a guard.
- `internal/configreg/configreg_test.go`: the local-layer pins drop `plan.lenses` from tapestry's denied keys,
  and a local override setting `plan.lenses: ""` is accepted.
- `pattern/PATTERN-config-layers.md` and `docs/overview.md` name `tapestry.plan.lenses` as open to the local layer.

## Design decisions

- An unknown fan name is still refused, at Plan-Write, by the twill directive's fan lookup, which names the key;
  the loader adds no check of its own.
- The `lean` profile keeps the plan writer's forks: with no Plan-Review round, they are the plan's only review.
  No profile changes here.

## Merge danger

**Door:** two-way
**Blast radius:** tapestry
