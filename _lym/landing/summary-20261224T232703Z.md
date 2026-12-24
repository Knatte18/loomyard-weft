# Climb Code-Review rounds with the profile on darn and sampler

The `solid` and `wide` run profiles reviewed a `darn` or `sampler` run no more than `light` did.
Their Code-Review rounds now climb with the profile, so choosing `solid` buys more review on every recipe:

| Profile | `loom.code.max_bounces` | `loom.code.hard_max_bounces` |
| --- | --- | --- |
| `speed` | 0 | 1 |
| `light` | 1 | 2 |
| `solid` | 2 (was 1) | 3 (was 2) |
| `wide` | 3 (was 1) | 4 (was 2) |

The values are in `internal/runprofile/template.yaml`.
Its header and `internal/runprofile/doc.go` no longer state one round for every profile.

## Design decisions

- This undoes the one-round cap of `9f3c9b021` for `darn` and `sampler` on purpose, with its measurement known:
  a second round found little, at about a tenth of the review's cost.
- The `tapestry` and `arras` blocks keep one Code-Review round, since `solid` already gives them more plan review than `light`.
- The `docs`, `research` and `driver` profiles are unchanged, and the reports under `docs/research` keep what was decided at their time.
- A hub's own `profiles.yaml` takes the new values at the reconcile after an upgrade, where it still holds the earlier template's value.
  A value the operator set stays.
- A hub whose `gate.risk` names `solid` or `wide` gets the new Code-Review budget on its `darn` and `sampler` runs, runs in flight included,
  since that budget is read from the profile each time.
- The test of the circling refusal at the hard cap in `internal/loomcli` now writes four review rounds, to reach `wide`'s cap of 4.

## Merge danger

**Door:** two-way
**Blast radius:** code-review
