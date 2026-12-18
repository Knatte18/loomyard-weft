All blocking findings are fixed; `lym loom validate-plan --lens-review` now answers `ok: true`, with only informational `create-new-unit` findings left.

- `card-missing-field/3-pairing-code`: added an `ImpactSummary:` to card 3.
- `uses-later-target/2-offer-public-data` (both): removed `internal/peercli#newHarness` from card 2's `Uses:`; card 2 needs only the helper as it exists before cards 11 and 12 edit it.
- `uses-later-target/9-peer-service-discovers`: moved `plan:lymnet/peerservice#Discovery` and `#Discovery.Run` from card 9's `Uses:` to its `Edit:`. Card 9's Intent has `Kick` wake the loop, which changes both; the Intent is unchanged.
- `dependency-undeclared` (cards 5, 10, 11, 12): added the named card under each `After:` (`2-offer-public-data` on 5, `8-offer-exchange` on 10, 11 and 12).

Left: nothing.
