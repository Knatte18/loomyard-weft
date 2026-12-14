# Gate fix reply

`lym loom validate-plan --lens-review` now answers `ok: true`.

## Fixed

- `card-missing-field/3-release-keys`: added `ImpactSummary:` to card 3.
- `card-missing-field/6-quarry-probe`: added `ImpactSummary:` to card 6.
- `dependency-undeclared/4-plugin-mirror`: added `After: 2-release-manifest` to card 4.

## Left

- The `create-new-unit` findings are informational and report the new units the plan creates.
