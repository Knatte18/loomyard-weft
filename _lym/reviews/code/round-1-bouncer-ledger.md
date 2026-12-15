---
round: 1
ledger:
    - key: research-study-acted-on-left-open
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: template-keeps-refused-profiles
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: merge-danger-door-blast-understated
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: orch-role-requests-reresolve-running-task
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: stale-recipe-default-wording
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: loomcli-doc-names-tapestry
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised six findings (F1 to F6). All are open.

- F1 is the BLOCKING one. It is the research preamble and index entry left at `status: open` after the change acted on the study.
- F2 and F3 are MEDIUM. F2 is the template that still offers refused profiles. F3 is the understated door and blast radius in the change description.
- F4 is a LOW design finding about orch role requests re-resolving a running tapestry or motif task to `light`.
- F5 and F6 are LOW stale wording in docs and comments.
