---
round: 2
ledger:
  - key: git-calls-halving-bar-not-met
    rounds: [1, 2]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: research-study-preamble-and-index-not-updated
    rounds: [1]
    status: resolved
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: bolt-repo-advanced-mutation-unasserted
    rounds: [1]
    status: resolved
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: summary-measurement-and-cause-claims-wrong
    rounds: [1]
    status: resolved
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: reaching-status-push-empty-backoff-check-dropped
    rounds: [1]
    status: resolved
    class: consistency
    severity: LOW
    fix: mechanical
---
Round 1 opened five findings.
Round 2 answered four of them as resolved: the study preamble and index entry, the Bolt `repo_advanced` mutation assertion, the summary's measurement and cause claims, and the empty-backoff check of a reaching status push.

One stays open.
`internal/boardengine`'s tier1 git calls read 4,799 (measured on d8202fee2, same as ffe69b6d1) against the board entry's 5,382, about 11% where at least half is required, so 2,691 or fewer.
Round 1 filed it as a `decision`; round 2 carries it as `design`, the parent having ruled the bar in scope.
The round-1 fixes touched only assertions and docs, so the fix is now to rewrite the package's remaining git-running tests as broad flows.

The latest review reports no other finding.
