---
round: 1
entries:
  - key: tier0-test-in-tier1-broadsync-test-file
    status: closed
    finding: F1
    reason: "Commit 199ed186f moves TestSpawnDetachedPush_StartsNoPusherInsideATent into the new tier0 internal/fabricengine/spawn_test.go with a file comment and its imports, drops the header line and tenting import from broadsync_test.go (now tier1 only), go vet passes and lint-tiers --base 6ee0988 answers ok"
---
