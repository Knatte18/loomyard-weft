# Gate fixer reply

## Fixed

- The `cmd/lym` build failure: `cmd/lym/stencilseed.go` now passes `context.Background()` to `PullThenCommitWritten`, so the seed pass still uses the process's pause gate.
  Committed as `fix: pass a context to the stencil seed pass's board write so cmd/lym builds`.
  `go vet ./cmd/lym` passes, with and without `-tags integration`.

## Left: the gate still fails

`lym gate test --gate darn-write` now builds and runs the tests, and tier1 fails in `internal/battencli`.
The report does not list these failures, and my one-line edit in `cmd/lym` did not cause them.

- `TestWire_PointsTheNetworkGateAtItsSlug`, at `internal/battencli/wire_seams_test.go:466`:
  "a network call after wire did not wait; want the gate pointed at the wired slug's entry".
- `TestPassNetworkGate/A_cancelled_passs_board_sync_stops_at_the_gate`.
  The run's output also holds a nil pointer dereference panic.

Log: `/home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261219T132018Z-tier1-3067809.log`.

The same run skipped 3 tests on the farm machine for a missing program or host capability, so it does not cover them.
