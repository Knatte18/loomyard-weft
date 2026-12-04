---
round: 1
ledger:
  - key: d3-orch-config-row-raises-own-level
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: d3-queue-move-at-full-new-permission
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: d3-verdicts-cannot-drive-accept-sites
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: d8-no-due-trigger
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d8-failed-chain-read-holds-note
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d8-held-rule-keys-on-creation-time
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d7-post-reaches-ancestor-orch
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d9-held-covered-notes-no-owner
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: d2-migration-misses-local-and-profiles
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d6-triage-types-list-encoding
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d3-unread-level-fails-open-clean-accept
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: parent-design-at-halts-run-level-calls
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: parent-full-motif-task-from-note
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: d6-type-labels-leak-into-module-labels
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: halts-wording-vs-sketch-promotion
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: d8-immediate-bound-misstates-tick-wait
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: d2-mail-count-in-criterion
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: untiered-acceptance-checks
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: d10-rationale-miscounts-terms
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first review; every finding is open.

- D3's table is the main defect area: the config row lets the orch raise its own level, the queue-move row adds a permission, the verdicts cannot drive the accept sites, and an unread level fails open for the clean accept.
- D8's tick rules lose today's behaviours: a due note sends no line, a failed chain read holds a note for good, and the creation-time rule holds notes fetched late.
- D7's post route can reach an ancestor orch, and D9 leaves held covered notes without an owner.
- D2's migration omits the machine-local carry and the profiles module; D6 names no list encoding for `beam.triage_types`.
- Two `decision` findings wait on the run's parent.
- The remaining findings are LOW or NIT wording and tier fixes.
