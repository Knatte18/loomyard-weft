# Gate fixer reply

## Fixed

- `card-missing-field/9-autonomy-table-pattern`: added card 9's `ImpactSummary:` field.
- `caller-uncovered/1-autonomy-level-names`: added `internal/orchengine#TestCompact_HookDeliveredPointerIsSkippedAndAStaleMarkIsTyped`, which holds the `autonomyOffLine` reference, to card 1's `Edit:`.
- `doc-go-unlisted/7-role-renders-table`: added `internal/stopclass/doc.go` to card 7's `Edit:`, with one Intent bullet:
  the package doc names `RenderActions` as the renderer of the action rows, and says `Decide` is the one reader of a row's verdict for a branch.
  Card 3's wording, "`Decide` is the one reader of the action rows", would otherwise be stale once the renderer reads them.

## Left (informational, not blocking)

- `create-new-unit/8-beam-triage` and `create-new-unit/9-autonomy-table-pattern`: the new units are what those cards create.
- `caller-uncovered/5-dobby-sites-ask-table`: the receivers behind `.On` are unresolved, and the finding does not block.

## Validation

`lym loom validate-plan --lens-review` returned `ok: true` with only the informational findings above, on two runs.
Neither run got a gate slot within its 1 minute wait,
so `caller-uncovered` and `delete-before-reference` ran by import-path scan instead of the type load.
