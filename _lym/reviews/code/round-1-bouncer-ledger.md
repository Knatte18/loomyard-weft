---
round: 1
ledger:
    - key: planholdwrite-allowlisted-not-removed
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: allowlist-doc-comment-kind-gap
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised F1 (BLOCKING, scope): `planHoldWrite` stays in production behind an allowlist entry rather than being removed.
It also raised F2 (LOW, consistency): the allowlist doc comment names no kind that fits the new entry; F2 only applies if the entry stays.
Both fixes are local and spelled out by the findings.
