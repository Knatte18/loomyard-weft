---
round: 3
focus:
  - "_lym/plan/01-takeover-status-bytes-test.md puts a test using internal/hubforge into internal/shedengine, whose TestMain in internal/shedengine/testmain_test.go calls tmuxkit.Main. Do the card's targets, text and ImpactSummary give that test binary what PATTERN-test-isolation requires, including for the git tests later cards move into the package?"
  - "_lym/plan/05-takeover-write-rule.md replays the takeover entry commit over a new origin tip. Compare what the rule rereads after the replay, and when it stops, with what commitEntry and rewriteOverOrigin in internal/fabricengine/takeoverwrite.go do on every attempt, including a replayed tip that holds no status record of the run, and the planned test rows for those cases."
  - "_lym/plan/06-handover-rule.md states when the parent branch is tagged and reset. Compare the stated condition, case by case, with parentAheadByOwnMergeOnly and its callers in internal/fabricengine/handover.go: no local tip, no upstream, tip equal to the upstream, no commit beyond the upstream, a parent behind its upstream, only the pair's own commits, one foreign merge commit at the tip, and a request naming no pair or no parent."
  - "_lym/plan/06-handover-rule.md plans the seam test TestHandOverTips and the TestHandOverFlows rows. Does a tier1 test in internal/fabricengine reach each action kind the card adds, the parent tag and reset included, and can the planned fixture produce the state the test asserts? Check newPairFixture for whether the prime's code branch has an upstream to be reset to."
---
