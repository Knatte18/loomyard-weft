---
round: 2
ledger:
    - key: code-store-write-grants-and-tenter-bump-unbuilt
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: grants-rule-held-by-parity-test-only
      rounds:
        - 1
      status: resolved
    - key: prime-refusal-after-tenter-check-start
      rounds:
        - 1
      status: resolved
    - key: no-landlock-root-lift-never-takes-effect
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: outdated-policy-way-forward-names-absent-hub
      rounds:
        - 1
      status: resolved
    - key: subdirectory-worktree-root-skips-git-probes
      rounds:
        - 1
      status: resolved
    - key: change-description-stale-on-grants-and-bump
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1 opened six findings.
Round 2 reports the grants drop and the tenter v0.6.0 bump built and passing tiers 0 and 1, the Held by line, the prime refusal order and the way forward fixed, and the subdirectory finding withdrawn on an accepted rebuttal.

Two items are open.
The change description was not updated when the grants drop and the bump landed, so it contradicts the diff (new this round, BLOCKING).
The no-Landlock item is down to comments: the arbiter accepted the code as it is, and the `TestTentReach` row comment that ruling asks for is not written.
