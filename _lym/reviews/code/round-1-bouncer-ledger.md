---
round: 1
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
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: prime-refusal-after-tenter-check-start
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: no-landlock-root-lift-never-takes-effect
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: outdated-policy-way-forward-names-absent-hub
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: subdirectory-worktree-root-skips-git-probes
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 opened six findings; there was no earlier ledger.

The diff builds D9's probes and prime refusal and the two PATTERN documents.
It does not build D8: `grants.yaml` still grants the code store's `objects`, `refs` and `logs`, `go.mod` still requires tenter v0.5.0, and both tier-1 tests the acceptance criteria name are absent.
The record says to merge `main` first and then bump tenter to v0.6.0; the run stays held if that version is not reachable.

The other open items are the order of the prime refusal against tenter's check start, the weak Held by line for the grants rule, and two LOW items (the way forward for a start outside a hub, and a worktree root below its checkout).

The no-Landlock lift is a choice for the parent: accept the refusal there, or widen D9.
