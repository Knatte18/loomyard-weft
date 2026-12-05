---
round: 2
ledger:
    - key: d5-landing-halt-kind-nonexistent
      rounds:
        - 1
      status: resolved
    - key: d5-budget-only-rerun-overrides-rule
      rounds:
        - 1
      status: resolved
    - key: d1-batched-event-can-be-lost
      rounds:
        - 1
      status: resolved
    - key: d1-late-event-window-unpinned
      rounds:
        - 1
      status: resolved
    - key: d1-flush-scope-drops-triage-outcomes
      rounds:
        - 1
      status: resolved
    - key: d4-granted-round-has-no-actor
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d8-digest-cannot-tell-wake-from-batched
      rounds:
        - 1
      status: resolved
    - key: d9-board-guard-bound-partly-unstated
      rounds:
        - 1
      status: resolved
    - key: d3-closes-segment-on-unchecked-premise
      rounds:
        - 1
      status: resolved
    - key: open-risks-parent-questions-triage-scope-and-entry-rules
      rounds:
        - 1
      status: resolved
    - key: d4-harden-bouncer-segment-unstated
      rounds:
        - 1
      status: resolved
    - key: d9-release-order-table-disagrees
      rounds:
        - 1
      status: resolved
    - key: acceptance-test-tiers-missing
      rounds:
        - 1
      status: resolved
    - key: d9-removed-triage-agent-still-in-record
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: d1-batched-events-stranded-across-levels
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d3-continue-does-not-close-no-fixer-ruling
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 opened design gaps in the batched-event path (D1, D8, D9), in the halt and cap handling (D3, D4, D5),
and in the bound of D9's board guard, plus parent questions in Open risks.
Round 2 resolved all of them but the D4 grant.
The parent's added entries removed D9's triage agent and its board guard from scope and settled the Open risks questions.

Open after round 2:

- The record body still prescribes the removed triage agent and asks the settled questions.
- D4 keys the granted round on cause `hard-cap`, while the Bouncer records cause budget at the cap with an open BLOCKING finding.
- D1 can strand `batched` events when the run's level differs from the flushing dobby's,
  and does not name the worktree whose key a task-worktree site reads.
- D3 closes a ruling that leaves no fixer work with a continue, which runs another round.
