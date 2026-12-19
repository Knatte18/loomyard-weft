---
round: 1
ledger:
    - key: unrowed-interpreters-hardcoded-in-shellguard
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: rows-reads-package-level-language-table
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: design-wrong
    - key: python-row-switch-off-advice-contradicts-foreign-script-row
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: mistyped-scoper-refuses-every-launch
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: change-description-door-and-python-claim
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: unknown-language-hubs-refused-every-interpreter
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: parse-admits-shared-script-interpreter
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: codex-overview-omits-foreign-script-row
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: interactive-exemption-untested
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
---
Round 1 raised nine findings, all open.
The two BLOCKING ones concern where the language data lives: a fixed perl/ruby/php list in shellguard, and `shellguard.Rows` fetching the shipped language table itself.
The MEDIUM ones concern the python row's advice against the new foreign-script row, a launch refusal on a mistyped `gate.scoper`, the change description, and an open choice on hubs whose language lym does not know.
The LOW ones concern table validation, one docs paragraph and a missing test.
