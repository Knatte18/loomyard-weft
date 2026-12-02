# Name recipe config files after motif and jacquard

`recipe-config-by-recipe` · Task · sketch, config, loom, weaver, webster · starting · Worktree-Create

Decision record: [Sketch](decision-recipe-config-by-recipe.md)

## Seen

Tapestry is motif followed by jacquard, but its config is not split that way (operator, 2026-11-30):

- `tapestry.yaml` (`internal/loomengine/tapestry.yaml`) holds `plan`, `plan_ahead`, `implementer` and `parts`.
  Every one of them governs a row after Discussion, so all of it is jacquard's config,
  and a jacquard run reads its implementer from `tapestry.implementer`.
- Discussion's settings, motif's part, live in `loom.yaml` under `discussion:` (`internal/loomengine/template.yaml`).

## Idea

Config follows the recipes:

- `tapestry.yaml` becomes `jacquard.yaml`, with its keys unchanged under the new module name.
- `loom.discussion` becomes `motif` config.
- Tapestry gets no config of its own: it runs motif's settings, then jacquard's.

## Found while scoping it (2026-12-02)

The move is no mechanical rename.
`implement-row-name` took it on and its writer stopped before starting it:

- The old settings sit in `tapestry.yaml` in `_bolt` and in every worktree's weft, and in the local and machine layers.
- `profiles.yaml` nests them per recipe, such as `{tapestry: {loom: {discussion: ...}, tapestry: {plan: ...}}}`.
- Board `run_settings` hold `tapestry.implementer`, and `_bolt`'s `loom.yaml` holds `discussion.reviewer_fan`.
- lym's key move tables move keys only inside one module.
  An automatic move from `tapestry` to `jacquard` and from `loom.discussion` to `motif` needs cross-module machinery in hubreconcile, configsync, profiles and run_settings.
- Refusing the old names instead, with a way forward, would stop every lym on every hub until each layer is moved by hand.

The design of the cross-module move is open, and it touches the same config loading as `config-version-skew`.
