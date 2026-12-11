---
round: 1
ledger:
  - key: capacity-row-narrows-halts
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: profile-project-row-triage-keys-at-full
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: queue-help-and-refusal-unlevelled
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: beam-autonomy-task-worktree-claim
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: orch-decided-adopt-runs-unruled
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: triage-stencil-keeps-project-notes
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: board-skill-task-decision-unlevelled
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: glossary-intake-entry-unlevelled
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: orchengine-doc-level-text-claim
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: overview-beam-entry-omits-autonomy-verb
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: adopt-row-omits-take-hold-limit
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: accept-held-cell-at-full
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
---

Round 1 raised 12 findings and none was BLOCKING.
They fall into three groups.

- Settlement table rows: the capacity row's `halts` cell, the profile-or-project row's triage half, the adopt row's missing `--take-hold` limit, and the held cell at `full`.
- The orch role: no rule says what happens to the runs taken over by an adopt the orch decided itself at `full`.
- Texts that did not follow the table: the queue help and refusal, the triage stencil, the board skill, the glossary, the orchengine package doc, the overview's beam entry, and the claim that `lym beam autonomy` runs from a task worktree.

The held-cell question is left to the run's parent.
