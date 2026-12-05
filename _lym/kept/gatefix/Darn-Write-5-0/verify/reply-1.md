Fixed nothing; I left the one listed failure. No commit made and the worktree is clean. I did not run `lym gate test --gate darn-write`, since no edit was made.

## Left: `farmwire.TestDecodePairing/FieldNames`

- **Failure:** `Handoff` has the JSON fields `handshake_version`, `pairing` and `slots,omitempty`. The test pins `handshake_version` and `pairing` only.
- **Cause:** commit `27aab0661` added `Slots` to `Handoff` (`internal/farmwire/messages.go:88`) and did not touch the test.
- **Why left:** the choice changes a frozen-message contract or a test's intended assertion, and neither the decision record nor the card makes it.
  `internal/farmwire/doc.go:124-126` says a frozen message's shape never changes in a later build except that Hello gains appended fields.
  `internal/farmwire/doc.go:114` says a server drains for a start of another slot count, which fits the new field.
  So the code and the doc disagree.
- **Two ways to clear it:**
  1. Keep `Handoff.Slots` as an intended frozen-shape extension.
     Change the `Handoff` row in `internal/farmwire/pairing_test.go:182` to `{"handshake_version", "pairing", "slots,omitempty"}`.
     Amend the `doc.go` frozen-messages paragraph to allow `Handoff` to gain it.
  2. Treat the field as a mistake.
     Remove `Handoff.Slots` and carry the slot count another way, such as `SlotsFlag` on the restart.
     This changes the new server's behaviour, so it needs the decision-record owner.
