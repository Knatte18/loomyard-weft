# Drop the inert pawl blocks and default from the starting run profiles

A pawl run's rows hold no review perch, so nothing read the `loom.code` bounds that the starting profiles set for it.
The default profiles line and `lym board profiles` still showed pawl as a recipe a profile tunes.

`internal/runprofile/template.yaml` no longer holds a `pawl` block in any profile, nor `defaults.pawl`.
A pawl run naming no profile now runs on the hub's own config.

## Existing hubs

With a `profiles.template-base` beside `profiles.yaml`, the reconcile judges each value separately:

- It removes the `pawl` values left as shipped and keeps those the hub edited, so a partly edited block loses the rest.
- It removes a `defaults.pawl: light` left as shipped, even when the hub edited `light`'s `pawl` block.
  A pawl run naming no profile then stops taking those edited values.
- A default the hub repointed stays while the profile it names keeps a `pawl` block.
- A repointed default naming a profile with no `pawl` block would keep the file from loading.
  The new one-time reinterpretation `profiles-pawl-default-dropped` drops it and flags the drop with a way forward.
  A default written through an alias or a merge key is flagged for a hand edit instead.

Without a base, the reconcile removes nothing.

## Design

- The arras and pawl default drops share one rewrite, `dropUncoveredDefault`, parameterized by recipe.
- The pawl reinterpretation is registered before `profiles-jacquard-blocks`, which stays last.

## Merge danger

**Door:** one-way
**Blast radius:** profiles
