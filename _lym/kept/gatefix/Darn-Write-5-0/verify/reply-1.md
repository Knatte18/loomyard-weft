Fixed `TestLoomcliTests_StayWithinTheBuilderCallCap`.
The new merge-task scenario pushed `internal/loomcli` to 230 fixture builder calls, over the cap of 222.
I added `parentFixture.headOf` and routed the HEAD reads in `landlocally_integration_test.go` and `parentpush_integration_test.go` through it.
The cap and every assertion are unchanged.

`lym gate test ./internal/loomcli` and `lym gate test --gate darn-write` exit 0, and `lym loom lint-comments` reports ok.
The fix is committed as `fix: bring loomcli's test files back under the fixture builder call cap`.
No failure was left.
