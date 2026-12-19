---
round: 1
ledger:
    - key: card19-parallel-steps-touch-process-global-state
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: subpath-anchored-prerun-proof-has-no-holder
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: design-wrong
    - key: card22-research-step-edits-outside-targets
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: card18-host-run-setup-unnamed
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: card15-misses-file-length-ratchet
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: card18-tented-step-wiring-order-open
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: card20-config-refusal-cases-left-to-run
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: card15-wrong-tier0-git-examples
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: card21-study-preamble-and-index-not-updated
      rounds:
        - 1
      status: open
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: card21-seedgitrepositoryroot-reaches-no-git
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: cli-rig-run-not-executein
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: card10-unreachable-batcher-fact
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: rule-move-and-cut-cards-focus-undriven
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: mechanical
---
# Cross-round narrative

Round 1 raised 13 findings.
They cluster in three places.

- The CLI flow cards (18, 19, 20) leave setup, wiring order, parallelism and the config-refusal shapes unsettled or wrong.
- The two cut cards (15, 21) and card 22 miss a ratchet target and a research preamble update, cite tests that reach no git, and carry a research step.
- The rule-move cards (2 to 10) were barely reviewed: their function fidelity and row lists were not driven.
