## Fixed

`TestLoomcliTests_StayWithinTheBuilderCallCap` (325 builder calls, cap 324), in commit `86eff602f`.

- The output-paths steps no longer copy a hub of their own.
  They run as a subtest on the backend-anchored hub the drift test already copies, with the same cases and assertions.
- `wiringfamily_drift_test.go` is renamed to `wiringfamily_backendhub_test.go`,
  and its test to `TestWiring_SeamsResolveDirsOverABackendAnchoredHub`, since it now covers both seams.
- The cap is unchanged.

`lym gate test --gate darn-write` exits 0.

## Left

Nothing.
