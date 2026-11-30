---
round: 2
ledger:
  - key: test-cache-key-named-bare-in-comments
    rounds: [1]
    status: resolved
  - key: live-runs-replay-cached-results
    rounds: [1]
    status: resolved
  - key: inherited-count-flag-disables-test-cache
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: tier-cache-flag-wiring-untested
    rounds: [1]
    status: resolved
---

Round 1 raised four keys.
Round 2 reports three of them resolved: the bare key names in comments, the live runs replaying cached results, and the untested flag wiring.

`inherited-count-flag-disables-test-cache` stays open.
Round 1 classed it `decision` and left open whether to document or change the behaviour.
The parent then ruled it in scope, and round 2 classes it `design` with a fix that names the code change, the test row and the doc wording.
