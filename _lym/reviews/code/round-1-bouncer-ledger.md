---
round: 1
ledger:
    - key: declared-placeholders-unreachable
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: refused-strand-aborts-resume-loop
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: revival-keeps-stale-scope-mark
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: doc-such-a-pane-misreference
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: refusal-test-duplicates-table
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 raised five findings: F1 (BLOCKING, dead DeclaredPlaceholders), F2 (MEDIUM, resume loop aborts on a refused strand), F3 (MEDIUM, revival keeps a stale ScopeRequired mark), F4 (LOW, doc paragraph order), F5 (LOW, duplicate test). All are open. There is no earlier ledger.
