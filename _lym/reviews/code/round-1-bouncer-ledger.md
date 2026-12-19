---
round: 1
ledger:
    - key: decision-add-envelope-stand-in
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: answerer-chain-read-refusal-way-forward
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: unknown-verb-outcome-reported-as-unrecorded
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: run-calls-spec-only-arbiter-restricted
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: overview-no-test-seam-parent-only
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: shedrecipe-doc-no-test-seam-parent-only
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: pattern-run-relay-that-line-referent
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: landing-summary-blast-radius
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised eight findings, all open.

- **Gating:** the relay's decide test hand-writes the `lym loom decision add` envelope. Its fix changes how the flow is pinned, and the review left the feasibility of both routes unverified.
- **Refusal and outcome wording:** the answerer refusal on an unread beam chain names a way forward that is refused, and a child that ends with no envelope is reported as a decision not recorded.
- **Stale or misplaced text:** the run-calls spec, the overview, the shedrecipe doc, the PATTERN-run-relay background file and the landing summary's blast radius.
