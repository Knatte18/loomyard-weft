---
round: 2
ledger:
    - key: relay-takeover-loses-inflight-questions
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: triage-record-cannot-carry-conclusion
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: triage-start-verb-unbounded
      rounds:
        - 1
      status: resolved
    - key: triage-release-reads-wrong-level
      rounds:
        - 1
      status: resolved
    - key: beam-yaml-cell-overrides-lost-in-fold
      rounds:
        - 1
      status: resolved
    - key: knockoff-slack-gate-false-premise
      rounds:
        - 1
      status: resolved
    - key: arbiter-budget-rules-overlap
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: drift-judge-ask-parent-drop-no-mechanism
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: local-layer-carry-false-premise
      rounds:
        - 1
      status: resolved
    - key: halts-hub-no-change-claim-false
      rounds:
        - 1
      status: resolved
    - key: drift-judge-row-side-behaviours-dropped
      rounds:
        - 1
      status: resolved
    - key: handed-triage-line-outcome-unstated
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: intake-start-lacks-failed-and-waiting-memory
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: release-offers-lack-facts
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: tidy-report-rest-reaches-no-one
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: tidy-recheck-misses-changed-note
      rounds:
        - 1
      status: resolved
    - key: module-children-caller-name-unstated
      rounds:
        - 1
      status: resolved
    - key: held-accept-refusal-removed-without-bound
      rounds:
        - 1
      status: resolved
    - key: held-line-doubles-knockoff
      rounds:
        - 1
      status: resolved
    - key: orch-override-at-halts-has-no-actor
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: handed-on-triage-line-gives-orch-no-step
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: off-to-halts-widens-three-rows
      rounds:
        - 1
      status: resolved
    - key: stall-flow-test-depends-on-other-task
      rounds:
        - 1
      status: resolved
    - key: criteria-lack-doc-checks-and-test-tiers
      rounds:
        - 1
      status: resolved
    - key: module-promote-release-departs-from-operator-decision
      rounds:
        - 1
      status: resolved
    - key: open-risk-stall-question-already-answered
      rounds:
        - 1
      status: resolved
    - key: one-rule-overreaches-cancel-adopt
      rounds:
        - 1
      status: resolved
    - key: piecer-loom-verbs-unbounded
      rounds:
        - 1
      status: resolved
    - key: tidy-remove-note-enforcement-label
      rounds:
        - 1
      status: resolved
    - key: glossary-task-line-contradicts-d8
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: old-off-stamp-not-stripped
      rounds:
        - 1
      status: resolved
    - key: triage-start-refuses-whole-line-over-one-note
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 2 narrative. Of round 1's 31 keys, 19 are resolved. Twelve stay open, and one new key was raised.

- **BLOCKING:** the arbiter's budget accept is stated backwards (round-2 F1). The triage record has no end, and its write guard stays open (F2). The new triage start verb refuses a whole line over one note it may not take (F3, new key this round).
- **MEDIUM, still open from round 1:** the drift carry misses a worktree the walk skips (F4). The sweep line under a worktree at `halts` is unsettled (F5). Intake memory facts are missing (F6). The carried offer memory cannot match `revised` (F7). D4's override rule omits the rows closed today (F8). D4 bars the orch from research notes (F9).
- **LOW:** three takeover details (F10). The tidy retry misreports removals (F11). The glossary and Open risks still hold the settled promote and release question (F12).
- **Mapping:** round-2 carries F7, F2, F8, F12, F13, F14, F20, F21, F1, F15 and F30 refer to round 1's finding order, which matches this ledger's order.
