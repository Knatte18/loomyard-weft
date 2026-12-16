---
round: 1
ledger:
    - key: drift-defer-sandbox-caller-permit-missing
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: long-help-hardcodes-config-key-names
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: printrecord-fifo-hang
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: judge-skips-bolt-shortname-check
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: board-read-rows-extra-flags
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: undeclared-flag-value-misread
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: help-words-anywhere-trigger-help
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: blast-radius-names-too-little
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: help-test-asserts-static-prose
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: lym-subdir-names-duplicated
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: doc-comments-refer-to-symbols
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised eleven findings. Two are BLOCKING: the drift defer caller permit never landed, and the sandbox CLI help hard-codes config key names. A design MEDIUM, the FIFO hang in records, and a scope MEDIUM, the missing Bolt shortname check in the judge, follow. The rest are LOW or NIT. All are open and have mechanical fixes.
