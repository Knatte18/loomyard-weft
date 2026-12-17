---
round: 4
ledger:
    - key: relay-takeover-loses-inflight-questions
      rounds:
        - 1
        - 2
      status: resolved
    - key: triage-record-cannot-carry-conclusion
      rounds:
        - 1
        - 2
      status: resolved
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
    - key: drift-judge-ask-parent-drop-no-mechanism
      rounds:
        - 1
        - 2
      status: resolved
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
      status: resolved
    - key: intake-start-lacks-failed-and-waiting-memory
      rounds:
        - 1
        - 2
      status: resolved
    - key: release-offers-lack-facts
      rounds:
        - 1
        - 2
      status: resolved
    - key: tidy-report-rest-reaches-no-one
      rounds:
        - 1
        - 2
      status: resolved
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
      status: resolved
    - key: handed-on-triage-line-gives-orch-no-step
      rounds:
        - 1
        - 2
      status: resolved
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
      status: resolved
    - key: old-off-stamp-not-stripped
      rounds:
        - 1
      status: resolved
    - key: triage-start-refuses-whole-line-over-one-note
      rounds:
        - 2
      status: resolved
    - key: d2-deferred-red-round-goes-to-parent-false
      rounds:
        - 3
      status: resolved
    - key: operator-only-steps-at-full-have-no-carrier
      rounds:
        - 3
      status: resolved
    - key: operator-step-classing-reads-error-text
      rounds:
        - 4
      status: open
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: operator-step-knockoff-post-drops-commands
      rounds:
        - 4
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: operator-item-slack-post-mentions-no-one
      rounds:
        - 4
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: arbiter-ruled-d2-edits-unapplied
      rounds:
        - 4
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Rounds 1 and 2 raised the bulk of the findings, and all of them are resolved. Round 3 raised two BLOCKING design findings: the D2 deferred-round claim, since withdrawn after a rebuttal, and the missing carrier for operator-only steps at full, now resolved.

Round 4 raised four BLOCKING findings on new keys. Three are defects in the newly added carriers: how the tenter refusal is classed as `operator-step` (F15), what the knock-off post names and whether a hold keeps it back (F16), and D6's Slack channel at full (F17). The fourth is that the arbiter's two ordered edits to D2 and its criterion are not applied (F18).
