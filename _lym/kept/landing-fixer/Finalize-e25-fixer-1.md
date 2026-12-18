verdict: fixed

## Parent changes

## Fixes

- `3debc3c4d` fixes the tier2 build failure in `internal/landingshed/finalize_queue_rules_test.go:204`: the call read three results from `gateChainCommit`, but the function now returns four, so the call takes the fourth result as well. `lym gate test --tier 2 ./internal/landingshed` passes.
