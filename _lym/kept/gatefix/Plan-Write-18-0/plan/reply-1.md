# Gate fix reply

`lym loom validate-plan --lens-review` now returns `ok: true`.

## Fixed

- `card-missing-field` on cards 13 and 19: added `ImpactSummary:`, summarising what each card's own text already says.
- `dependency-undeclared` on card 3: added `2-root-gate-rules` under `After:`.
- `dependency-undeclared` on card 20: added `13-claude-hook-table` under `After:`.
- `seam-test-unlisted` on card 9: listed the named `battencli`, `loomcli` and `envkit` seam tests under `Uses:`, since the card is test-only in `shuttleengine` and leaves them unchanged.
- `doc-go-unlisted` on card 1: listed `internal/shuttleengine/doc.go` under `Uses:`.

## Left

- No blocking finding is left.
- The `create-new-unit` findings are informational and match what the cards intend.
