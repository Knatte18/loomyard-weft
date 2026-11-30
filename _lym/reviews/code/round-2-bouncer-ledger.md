---
round: 2
ledger:
  - key: fabric-test-code-net-growth
    rounds: [1, 2]
    status: open
    class: scope
    severity: BLOCKING
    fix: design-wrong
  - key: dirty-paths-read-after-replay-locks-released
    rounds: [1]
    status: resolved
  - key: engine-stops-push-retry-loop
    rounds: [1]
    status: resolved
  - key: core-tables-miss-verdict-branches
    rounds: [1]
    status: resolved
  - key: run-fsm-background-names-moved-test-old-package
    rounds: [1]
    status: resolved
  - key: weft-pull-warning-logged-late
    rounds: [1]
    status: resolved
  - key: moved-heddle-replay-rows-assert-less
    rounds: [1]
    status: resolved
  - key: board-name-scan-misses-bolt-pull-readers
    rounds: [1]
    status: resolved
  - key: stale-removal-test-comment-outdated
    rounds: [1]
    status: resolved
  - key: duplicate-first-outcome-lookup
    rounds: [1]
    status: resolved
---

Round 2 resolves every round-1 key except the growth of fabric's test code, and raises no new finding.

That key stays BLOCKING: the net is +324 lines over the review range.
The round-1 cut removed duplicate Bolt pull cases and repeated setup without changing the sign.
It stays `design-wrong`, because the finding leaves the choice of cuts open
and does not verify that a net shrink is reachable without dropping a rule.

The review notes, outside its findings, one uncovered verdict branch in `pullRecordsVerdict`
and two engine reads or hand-offs whose tests were removed before the fixes.
Further cuts press against that coverage.
