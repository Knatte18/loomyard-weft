---
round: 3
focus:
  - "internal/gateslot/pool.go, TierEnv and HolderEnv: a non-tier slot holder's child (such as a card's Verify line, internal/cardverify/runner.go, or a drift step, internal/driftengine/steprun.go) inherits a GOFLAGS value opening with -count=1. Does a tier with test_cache and without NoCarry, started there through lym gate test, cache both when the tier's env sets no GOFLAGS and when it sets its own, while a -count in the tier env's GOFLAGS, a later -count in the inherited GOFLAGS or one after -- still wins, and non-caching and live runs still get -count=1? Check commits c219c3308 and a032c4e4c and the tests that cover these cases."
  - "TierEnv's and TestCacheOffFlag's doc comments in internal/gateslot/pool.go and the test-cache paragraph of internal/gatecli/doc.go: do they state which inherited or own -count flag a caching tier drops or keeps, and which runs are forced to -count=1, as the code behaves?"
  - "_lym/landing/summary.md: does the diff bear out its claim about which commands of a caching tier run without -count=1, given the cases that stay uncached (carry false, manual tier, billed tier, --no-carry, --copies, reuse false) and the handling of an inherited -count=1?"
---

The entries cover the one open question and the text that describes its behaviour.
