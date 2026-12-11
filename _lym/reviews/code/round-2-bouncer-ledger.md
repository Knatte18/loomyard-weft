---
round: 2
ledger:
    - key: capacity-row-narrows-halts
      rounds:
        - 1
      status: resolved
    - key: profile-project-row-triage-keys-at-full
      rounds:
        - 1
      status: resolved
    - key: queue-help-and-refusal-unlevelled
      rounds:
        - 1
      status: resolved
    - key: beam-autonomy-task-worktree-claim
      rounds:
        - 1
      status: resolved
    - key: orch-decided-adopt-runs-unruled
      rounds:
        - 1
      status: resolved
    - key: triage-stencil-keeps-project-notes
      rounds:
        - 1
      status: resolved
    - key: board-skill-task-decision-unlevelled
      rounds:
        - 1
      status: resolved
    - key: glossary-intake-entry-unlevelled
      rounds:
        - 1
      status: resolved
    - key: orchengine-doc-level-text-claim
      rounds:
        - 1
      status: resolved
    - key: overview-beam-entry-omits-autonomy-verb
      rounds:
        - 1
      status: resolved
    - key: adopt-row-omits-take-hold-limit
      rounds:
        - 1
      status: resolved
    - key: accept-held-cell-at-full
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: module-knockoff-lists-contradict-full-cells
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised 12 findings, none BLOCKING.
They covered the settlement table rows, the orch role's handling of runs taken over by an adopt the orch decided itself, and several texts that did not follow the table.
Round 2 resolved all of them except the held accept-over-BLOCKING cell at `full`.
That cell is a LOW decision finding, already settled by ruling `arbiter-r1-952e81` with a follow-up note, and is left to the run's parent.

Round 2 opened one BLOCKING design finding.
The adopt and cancel rows now give the orch those steps at `full`, but the autonomy module's run-notice and chase stencils still list an owner halt, any takeover of a run onto this machine and giving a run up as knock-offs at every level.
The orch follows the module's instruction over its own rules, so the two rule sets disagree again.
The fix conditions those knock-off entries on the table's cell.
