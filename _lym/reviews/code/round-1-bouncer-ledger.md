---
round: 1
ledger:
  - key: tmux-tier-refusal-claim-exceeds-enforcement
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: rubric-bullet-drops-answer-key-whole-tier-ask
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: no-whole-tier-route-under-full-autonomy
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: arbiter-stencil-lacks-tmux-tier-limit
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: merge-danger-blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opens every key.
The gating one is the overclaim: the refusal message and its copies in docs, help and stencils say no agent session starts a whole tmux-tier run,
while a `--gate` call that lists the tier passes the refusal.
The other keys concern routes and coverage around the same limit
(an ask the answer key itself records, a parent under full autonomy, the arbiter's own recording)
and the change description's blast radius.
