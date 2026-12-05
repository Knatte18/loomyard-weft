Both failures are fixed and committed as one `fix:` commit. `lym gate test --gate darn-write` now passes tier1 and tier0.

- `TestDecodePairing/FieldNames`: the earlier commit removed `installed` from `ProvisionState`, so the test now expects `["ready" "down"]`.
- `TestServerReusesItsRAMRoot`: the server now makes its `trees` and `builds` stores at start, so the test expects those two entries beside `gocache` and `lymfarm.log`.
  The leftover directory is still expected gone and the cache kept.

Both commit trailers record the loosened checks.

Nothing was left unfixed.
