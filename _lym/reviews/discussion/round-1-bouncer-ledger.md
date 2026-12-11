---
round: 1
ledger:
  - key: slack-narrowing-enforcement-point
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: hard-cap-operator-alone-mark-at-full
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: accept-held-override-held-below-full
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: override-key-shape-unknown-to-configengine
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: run-agent-writes-beam-override
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: unread-or-absent-override-place
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: slack-thread-header-facts
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: pending-reply-state-holder
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: enforcement-per-row-mixed-cells
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: landing-notice-autonomy-cells-key
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: knock-off-opener-sole-parser
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: circling-way-forward-unread-level
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: acceptance-misses-refusals-and-rerender
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: report-line-inside-slack-reply
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: halts-operator-kinds-omit-tidy-remove-note
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: escalation-forward-settled-landed
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised 16 findings: 6 BLOCKING, 7 MEDIUM and 3 LOW, with 10 of class `design`.
All are open.
The weight is in two areas: the autonomy cell overrides (key shape, who can write one, what an unreadable place answers, what a `held` override really holds) and the Slack surface (where the narrowing is enforced, the thread header, the pending reply).

Two points in the review's fix texts sit against the writer's rules, and matter when a later round judges the revised record:

- The key-shape fix offers to leave an end-to-end confirmation to Plan, while the rubric flags a fact the design rests on that is left for later.
- The Slack-facts fix asks for file-and-line citations, which the discussion writer is told not to gather; evidence named by source meets the writer's rule.
