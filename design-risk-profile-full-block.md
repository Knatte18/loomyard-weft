# Risk rank lays the whole review profile, not only the budget

`risk-profile-full-block` · Note · enhancement, loom, profiles

Depends on: [`risk-tier-by-paths`](design-risk-tier-by-paths.md)

## Seen (2026-12-01)

`risk-tier-by-paths` ranks a change by the paths it touches and picks a review profile for that rank.
The rank lays only `loom.code.max_bounces` and `loom.code.hard_max_bounces` from the named profile over the run's config (`ApplyCodeBudget` in `internal/loomcli`).
It drops the profile's other keys, such as `reviewer_model` and `reviewer_fan`, and other modules' keys,
so a low-risk change still gets the full reviewer model and fan (Code-Review round 1, F6).

## Idea

Lay every `loom.code` key of the profile's block over the run's config, renaming `ApplyCodeBudget` to match,
with a `TestApplyCodeBudget` row for `reviewer_model` and `reviewer_fan`.
Update the `template.yaml` risk comment and the `loomcli` `doc.go` Risk budget paragraph.
