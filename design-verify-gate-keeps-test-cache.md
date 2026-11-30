# Gate runs inside card Verify and drift steps keep no test cache

`verify-gate-keeps-test-cache` · Note · enhancement, gate

Depends on: [`tier-result-cache-back`](design-tier-result-cache-back.md)

## Seen

Code review of `tier-result-cache-back` (finding F3): a gate run started by a card's Verify line or a drift step inherits the slot holder's `GOFLAGS` from `HolderEnv` (`internal/gateslot/pool.go`), which opens with `-count=1`.
That flag follows the tier's flags and wins, so a tier with `test_cache` on still caches nothing there.
Card Verify lines run many times per Webster run, so they lose the most from it.

## Idea

Make the caching branch of `TierEnv` drop the `-count=1` token `HolderEnv` places first in the inherited `GOFLAGS`, and test it with a base `GOFLAGS=-count=1 -p=4 -trimpath`.
Keep a hub's own `-count` winning only where the hub set it, not where `HolderEnv` did.
