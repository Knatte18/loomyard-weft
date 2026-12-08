---
round: 1
ledger:
  - key: ordering-rule-misses-drafts-in-one-batched-offer
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: level-flap-step-reads-mail-before-window
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: released-draft-guard-misses-batched-offer-line
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: batch-only-covers-drafts-due-at-same-tick
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: send-doc-promises-run-or-slug
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: batched-offer-event-names-no-draft
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: unpark-makes-draft-due-without-window
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: kind-and-stencil-docs-describe-one-draft
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 opened eight keys.
Two gate: the level-flap step of the offer test reads its mail before a fresh wait could pass,
and the released-draft guard's prefix misses an offer line naming several drafts.
The batching scope question, whether drafts written minutes apart should share an offer, is the parent's decision.
The rest are doc, stencil and event-record corrections.
