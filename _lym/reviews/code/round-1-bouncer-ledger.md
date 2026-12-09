---
round: 1
ledger:
  - key: open-session-lacks-gate-rule
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: overview-still-says-one-hour-subagent-cache
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: darn-fragment-comment-says-subagents-run-gate
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
---

Round 1 raised three MEDIUM findings.
F1 (`open-session-lacks-gate-rule`): an opened session under one hour exports the role's TTL to its forks but gets no gate rule in its appended prompt.
Fixing it changes what the open session's prompt carries, so it needs a fresh review.
F2 (`overview-still-says-one-hour-subagent-cache`): `docs/overview.md` still describes one-hour subagent caches.
F3 (`darn-fragment-comment-says-subagents-run-gate`): the `DarnFragmentMakeChange` doc comment contradicts the changed stencil.
F2 and F3 are local text corrections with the replacement text given.
