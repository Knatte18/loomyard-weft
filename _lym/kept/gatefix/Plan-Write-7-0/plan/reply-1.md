# Gate fix reply

`lym loom validate-plan --lens-review` now answers `ok: true`, with only the informational `create-new-unit` findings.

## Fixed

- `uses-later-target`, cards 1, 3, 4 and 5: removed each reported `Uses` entry that a later card targets.
  No card was reordered, and no card's work changed.
- `seam-test-unlisted`, cards 4 and 6: card 6 now lists `internal/farmwire_test#TestDecodePairing` under `Edit`.
  The test pins `LeaseRequest`'s field names, so card 6's new `Peer` field changes it.
  Card 6's Tests section gained one line saying so.
  Card 4 is covered by that later edit.

## Left

Nothing.
