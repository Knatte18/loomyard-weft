# Jacquard owns its build-row settings, and tapestry reads them from jacquard

`jacquard-owns-build-settings` · Note · enhancement, config, loom, shed

## Seen (2026-12-01)

Since the `jacquard` recipe was added, tapestry is its Motif and Jacquard blocks, and the build rows after Discussion are jacquard's.
Their settings still live in the `tapestry` config module: `tapestry.implementer`, `tapestry.plan`, `tapestry.plan_ahead` and `tapestry.parts`.
`contracts/recipes/jacquard-recipe.yaml` reads `implementer_setting: tapestry.implementer`, so jacquard takes its implementer from tapestry.

## Operator decision (2026-12-01)

The ownership is the wrong way round: jacquard owns these fields, and tapestry uses jacquard's.

## Idea

Move the settings of jacquard's rows into a `jacquard` config module (`jacquard.implementer`, `jacquard.plan`, `jacquard.plan_ahead`, `jacquard.parts`),
and have tapestry's Jacquard block read them from there.
Carry each hub's tuned values over with a config reinterpretation, as earlier key moves did, so a hub's `tapestry.implementer: weaver` becomes `jacquard.implementer: weaver`.
Update the recipe contract, the implementer spec, `docs/overview.md` and the template comments that name the old keys.
