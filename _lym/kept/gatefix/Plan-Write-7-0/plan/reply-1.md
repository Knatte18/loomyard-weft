# Gate fix reply

## Fixed

- `uses-later-target/9-start-engine`: removed `lymnet/farmserve/doc.go` from card 9's **Uses**.
  Card 9 does not edit it, and card 14 owns that edit.
- `caller-uncovered/9-start-engine` for `lymnet/farmserve/export_test.go:12`:
  added `lymnet/farmserve#MissingPackages` (the test alias var) to card 9's **Delete**.
  The validator no longer reports that reference.

## Left

- `caller-uncovered/9-start-engine` for `lymnet/farmserve/provision_test.go:149`:
  `TestMissingPackages` calls `farmserve.MissingPackages`, which card 9 deletes, and no card covers it.
  Fixing it means moving the test to `lymnet/peerengine_test` against `peerengine.MissingPackages` (a new Create and a Delete or Edit),
  or dropping it.
  Either changes a card's scope or a test, and the record does not choose.
  The writer must decide; the card text only says the entry test's packages subtest keeps covering the parser.
- `create-new-unit/8-farm-process-units`: informational, nothing to fix.

## Lens review

`_lym/plan/lens-review.md` exists and was not touched.
`lym loom validate-plan --lens-review` reported no lens-review finding.
