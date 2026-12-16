---
round: 1
ledger:
  - key: log-path-clipped-from-spent-fixers-reason
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: fixer-count-includes-failed-spawn
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: verify-gate-failure-doc-comment-contradiction
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1: the review approved the change overall and reported three findings.

- `log-path-clipped-from-spent-fixers-reason` (F1): the card hint is rendered after the log location, so with several failing identities the clip can drop the path from the reason. The review worked this out from the code and did not run the case.
- `fixer-count-includes-failed-spawn` (F2): the reported fixer count includes one whose spawn failed.
- `verify-gate-failure-doc-comment-contradiction` (F3): the doc comment of `RenderVerifyGateFailure` disagrees with what the same comment and the code write.
