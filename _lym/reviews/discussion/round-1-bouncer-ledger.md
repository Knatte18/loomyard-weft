---
round: 1
ledger:
    - key: d6-landingshed-flows-no-reachable-deps
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d4-kept-fakes-false-premise
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: overlap-fixture-pair-add-followup-push-destination
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: d7-gitrepo-builder-cap-false-reason
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: d8-d9-test-count-rises-before-deletions
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: d9-criterion-redundancy-line-is-stderr
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: d3-fabricengine-rule-moves-left-to-plan
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: d11-kept-for-tests-stand-ins-marked-done
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: wait-for-testtiming-redundancy-memory
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: mechanical
    - key: d2-d3-move-lists-name-pure-rules
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: d4-misquotes-stand-ins-pattern-git-output
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: d8-git-calls-field-unpinned
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: notes-verifygate-file-contradicts-d5-package
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round, so every key is new and open.

The two BLOCKING keys are premises the design rests on: the landingshed flows have no stated way to get real dependencies, and the kept-fake list names a fake that no test declares.

Three further design keys are at MEDIUM: gitrepo's missing builder cap, the test-count rise before the deletion cards, and the fabricengine rule research left to Plan.

Two keys are questions for the run's parent: the overlap with another running task on the push-destination code, and whether to wait for the redundancy memory fix.
