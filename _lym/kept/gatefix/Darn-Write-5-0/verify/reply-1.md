Fixed: the three `TestFallbacksOverAScriptedFarm` rows that wanted `SkippedRerun.Binaries: 1` and got 0.

Cause: the local-run fixtures printed `go test -json` events with no `Time`.
The counter reads a test binary launch from the gap between a package's start event and its next event,
so without times no launch was counted.
The fixtures in `internal/gatecli/farmroute_integration_linux_test.go` now carry times on the local start event and on the `TestNeedsUV` run event.
No assertion was changed, and no product code.

Committed as `fix: give the local rerun fixtures the event times a test binary launch is read from`.
`lym gate test --gate darn-write` now passes: tier1, tier0 vet and tier0 guard all exit 0.

Left: nothing.
