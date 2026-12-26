---
round: 1
ledger:
    - key: hook-recording-not-recaptured
      rounds:
        - 1
      status: open
      class: decision
      severity: BLOCKING
      fix: mechanical
    - key: ask-end-test-stubs-own-verb
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: elicitation-dropped-beside-open-ask
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: denied-call-ask-waits-for-batch-end
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: interrupted-ask-stays-open
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: idle-notice-after-ask-end-ignored
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: doc-overstates-state-restored-after-asks
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1: seven findings, all new and all open.
The review reports that the change fixes the reported case (the session reads busy once the dialog's call has ended).
The two blockers are test-side rules of `PATTERN-test-stand-ins`: the hook-capture corpus was not recorded again, and the ask-end test stubs the `hook-ask-end` verb.
The rest concern when an ask opens and ends: elicitation dialogs, denied or timed-out calls in a batch, interrupts, idle notices, and one doc sentence.
The recording (and the choice on denied calls) waits on the run's parent.
