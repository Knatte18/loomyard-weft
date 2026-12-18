---
round: 1
ledger:
  - key: cap-prose-omits-carried-grant
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: repeated-escalation-reads-carried-grant-fresh
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: loomcli-fake-grant-comment-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised three findings, none gating.

- `cap-prose-omits-carried-grant` (F1): several sites say a grant lifts the cap past the granted round, but a grant carried into a later generation raises it only by one.
- `repeated-escalation-reads-carried-grant-fresh` (F2): the escalation record holds no generation, so identical bytes in a later generation pass the digest check. The proposed fix adds a field to the grant file.
- `loomcli-fake-grant-comment-stale` (F3): the fake's comment still describes the rule the diff replaced.
