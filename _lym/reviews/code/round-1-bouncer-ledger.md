---
round: 1
ledger:
    - key: narrow-engine-test-of-bolt-squash-switch
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: loosened-check-trailers-missing
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: squash-drops-history-reports-read
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: closing-pull-failure-names-no-way-forward
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: squash-outcome-lost-on-state-write-failure
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: dobby-outcome-comments-contradict-verb
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: bolt-squash-background-false-divergence-refusal
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: folded-read-tip-has-no-replay-twin
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: expiry-assertion-excuses-any-ref
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: outcome-day-comment-names-wrong-day
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: fabric-boundary-background-expiry-wording
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised eleven findings: one BLOCKING, two MEDIUM, six LOW and two NIT.
The review reports that the diff builds D1 to D8 and that every declared PATTERN change is in it with its declared text.

The BLOCKING finding is a narrow engine test of the squash switch key, which plan card 8 asks for and PATTERN-fabric-core forbids.
The two findings whose fix touches a decision are the loss of board history that `lym report` reads, and the missing replay twin when the read tip itself folds.
The rest are local corrections to tests, error text, event recording, comments, commit trailers and background wording.
