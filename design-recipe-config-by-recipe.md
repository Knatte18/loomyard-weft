# Name recipe config files after motif and jacquard

`recipe-config-by-recipe` · Task · enhancement, config, loom, weaver, webster

Depends on: [`implement-row-name`](design-implement-row-name.md)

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

The hub value set on 2026-11-30, `implementer: weaver` in the prime's `tapestry.yaml`, moves with it.
A hub that still holds the old file or keys is migrated, or refused with a way forward naming the new ones.

The change is a mechanical rename with nothing else in it.
The operator decided on 2026-11-30 that it does not run alone, since the queue is long:
it runs beside other runs, chained only against tasks that change the same config files or keys.
