---
round: 1
ledger:
  - key: triage-waits-ignore-started-run-paths
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: draft-offer-line-says-module-label
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: triage-spec-writes-outside-listing
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: draft-offer-stencil-compares-touches-for-started-runs
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: plan-targets-reduced-to-directories
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: stale-label-wording-docs-help
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: run-path-read-errors-silent
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: release-refusal-names-depends-on
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: upsert-help-says-every-notice-chains
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised nine findings: four MEDIUM and five LOW.

The main thread is that path-overlap waits did not reach every consumer and every piece of wording.
Triage note waits still compare recorded touches alone.
The draft-offer line, the draft-offer stencil, the triage spec and several docs and help texts still describe the older rule, or ask for something the code does not allow.

The triage-waits key was relabelled from `scope` to `design` in this round's verdict.
