---
round: 1
ledger:
    - key: zero-keepwarm-cap-removes-slot-wait
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: run-plan-gates-keep-one-minute-wait
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: one-counts-source-for-four-counts
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: older-landing-printed-as-newest
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: parent-cost-fallback-not-comparable
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: validate-plan-stencils-name-no-timeout
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: merge-danger-understated
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: join-parts-slot-wait-per-part
      rounds:
        - 1
      status: open
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: empty-type-load-silent
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: mixed-rise-finding-contradicts-itself
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: gate-test-help-misstates-target-tiers
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: package-doc-missing-new-baseline-keys
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: self-check-text-skips-passing-envelope-findings
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: landing-cpu-time-unrounded
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
# Cross-round narrative

Round 1 raised 14 findings, all open. They fall into three groups:

- **Where the longer slot wait reaches and what it does:** the zero cap on Codex, the run's own plan gates, the stencils' timeout, the per-part wait in join-parts, the silent empty type load and the self-check text.
- **What the cost finding claims:** the shared counts source, the choice of newest landing, the fallback instructions, the mixed-rise sentence and the unrounded CPU time.
- **Texts beside the change:** Merge danger, the help line and the package doc.

The join-parts key is carried at BLOCKING because it cites `PATTERN-daemon-wakeups`; the review rated it LOW.
