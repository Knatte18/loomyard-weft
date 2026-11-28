---
round: 1
ledger:
    - key: preflight-key-names-from-literals
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: wire-time-profile-refusal-no-way-forward
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: preflight-weaver-config-fault-misreported
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: summary-merge-danger-blast-radius
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: batcher-module-registration-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: preflight-closure-paths-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: webstercli-way-forward-names-only-batcher-yaml
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: stale-single-active-batchifier-wording
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: run-settings-active-refusal-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: weaver-stuck-reason-key-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: preflight-way-forward-assertion-tautological
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: wiring-configured-webster-profile-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: local-layer-retired-active-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: retire-active-non-scalar-value-reported-empty
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
    - key: redundant-webstercli-retired-active-row
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first ledger.
The weight is in how the per-implementer batch profile is resolved and refused:
key names rendered from literals, a wire-time refusal with no way forward,
and a Preflight check that reports a `weaver.yaml` fault as a batchifier fault.
The rest is missing or tautological test coverage, leftover wording and the change description's blast radius.
