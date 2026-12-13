---
round: 1
ledger:
    - key: quit-exit-orphans-holder-group
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: stacks-file-judged-by-mtime
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: kept-stacks-unnamed-without-lock
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: quitrecord-guards-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: sigquit-send-error-swallowed
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: child-process-rule-lists-omit-quitrecord
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: summary-overstates-stderr-file-contents
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: proc-doc-omits-quitprocess
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 opened eight findings: one BLOCKING, three MEDIUM, three LOW, one NIT.

The main one is that `QuitRecord` followed by `EndRecord` loses the holder's group and descendants when the holder exits on SIGQUIT.
The docs, the child-process pattern file and the change description all claim `EndRecord` ends what is left.
The other open points concern how the stacks file is chosen and named, test cover for `QuitRecord`, its send-error handling, and doc wording.
