# Gate fix reply

`lym loom validate-plan --lens-review` returns `ok: true` after these edits.

Fixed:

- `card-missing-field/21-shedverbs-loop-flows`: added card 21's `ImpactSummary:` field.
- `dependency-undeclared/26-loomshed-rework-rule`: the validator read the phrase "first card 1" in card 26's Intent as a reference to card 1.
  Reworded that test row with the same meaning; `After:` is unchanged.

Left: no blocking failure. The `create-new-unit` findings are informational.
