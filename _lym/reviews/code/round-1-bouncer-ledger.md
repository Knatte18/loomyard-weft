---
round: 1
ledger:
    - key: execkit-breaks-testkit-osexec-ban-text
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: loop-lock-hold-detached-from-probegrace
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: testspeed-background-omits-execkit-forms
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: execkit-rule-no-exception-for-proc-tests
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: pattern-md-entry-reword-beyond-scope
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: windows-branch-double-counts-process
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
Round 1: six findings, one BLOCKING (the PATTERN-test-isolation background still bans os/exec in the testkit, which execkit now breaks), one gating MEDIUM design finding (the re-exec lock hold is no longer tied to lock.ProbeGrace), three LOW and one NIT. Every fix is given in the finding text. Nothing recurs, because this is the first ledger.
