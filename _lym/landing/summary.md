# Climb Code-Review rounds with the profile on darn and sampler

Under profiles `solid` and `wide`, a `darn` or `sampler` run got the same single Code-Review round as under `light`.
`solid` is meant to give more review than `light` on every recipe, so these blocks climb with the profile again.
This replaces the one-round cap on these two recipes.

| Profile | `loom.code.max_bounces` | `loom.code.hard_max_bounces` |
| --- | --- | --- |
| `speed` | 0 | 1 |
| `light` | 1 | 2 |
| `solid` | 1 → 2 | 2 → 3 |
| `wide` | 1 → 3 | 2 → 4 |

The added rounds raise the cost of `solid` and `wide` runs.
The cap was set because a second round found almost no defect, and that cost is accepted here.

The `arras` and `tapestry` blocks keep one Code-Review round, since there `solid` already gives more plan review than `light`.
The header of `internal/runprofile/template.yaml` and the package doc in `internal/runprofile/doc.go` state the new rule.

A hub's own `profiles.yaml` takes the new values through the config reconcile after an upgrade,
where it still holds the earlier shipped value.
A value the hub changed itself is kept.

## To check by hand

- After an upgrade, check that `lym board profiles` shows the table's values for `darn` and `sampler`.
  This was not run against an upgraded hub.
- The `outcome` in the preamble of `docs/research/arras-code-perch-yield.md` still says
  that every starting profile runs the Code-Review perch for one round, which is no longer true.
  It is left as the record of what was decided on 2026-12-10.

## Merge danger

**Door:** two-way
**Blast radius:** runprofile
