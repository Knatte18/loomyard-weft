All blocking findings are fixed; `lym loom validate-plan --lens-review` exits 0 with only the informational `create-new-unit` findings.

Fixed:
- `dependency-undeclared`, card 5: added `2-listener-reports-and-pushes` and `3-farm-pin-and-records` under `After:`.
- `dependency-undeclared`, card 6: added `4-farm-takes-pushed-release` under `After:`.
- `dependency-undeclared`, card 7: added `3-farm-pin-and-records` under `After:`.
- `doc-go-unlisted`, cards 2, 6 and 7: listed `internal/gatecli/doc.go` under `Uses:`.
  The package doc says nothing these cards change, and no card targets it.

Left: the `create-new-unit` findings, which are informational and intended by their cards.
