Card 2 entry-revision-check: the card gate passed but the batch gate failed on the test-only code guard.

The card gate runs tier0 and the lint steps only, so `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` ran first in the batch gate.
Board.Expecting is reached only from tests until card 4's board server calls it, so it needed an allowlist entry in `cmd/lym/testonlycode_linux_test.go`,
and buildView, now reached through the write section's check, made its entry stale.
The card's file list does not name that allowlist, so a card that adds a function only tests call should name it.
