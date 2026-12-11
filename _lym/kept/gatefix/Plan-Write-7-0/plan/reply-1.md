# Reply to report-1

## Fixed

- `uses-later-target` on cards 1 and 3: removed the `Uses` lines for `internal/creelengine#Request` and `#Response` from `01-creel-broker-call.md` and for `internal/creelengine#Options` from `03-strandbroker-client.md`.
  Card 9 edits those three symbols.
  I dropped the lines rather than renumbering all the cards, and no card's scope or decision changed.
  The two cards still name `Request.Broker` and `Response.Broker` in their Intent text.
- `dependency-undeclared` on card 10: added `5-shuttle-gate-through-seam` under After.
- `dependency-undeclared` on card 11: added `2-shuttle-brokered-runner` under After.
- `doc-go-unlisted` on card 11: listed `internal/creelcli/doc.go` under Uses.
  The card's creelcli changes are test-only, so the doc stays as it is.
  Cards 3 and 9 extend that file and run before card 11.

## Left

Nothing.
`lym loom validate-plan --lens-review` now answers `ok: true`.
Only informational `create-new-unit` findings remain.
The lens review record was not touched, and it is not missing or incomplete.
