---
round: 1
ledger:
    - key: failed-stop-write-not-hard-stop-for-drivers
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: unrecorded-stop-trailing-way-forward-says-rerun
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: dead-loop-detail-omits-unrecorded-write
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: doc-claims-error-opens-with-write-error
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 opened four keys.

- `failed-stop-write-not-hard-stop-for-drivers` (F1): when `WriteFailedStop` fails, the loop changes only the envelope's error text and clears `transient`.
  Both drivers still re-step or re-launch by `kind` and `loop.interrupt_policy`, so an interrupted stop under reinvoke is re-stepped onto a status file that reads running.
  The proposed fix gives the envelope an empty kind, the stop both drivers already hand back (driverules.go:291, the shed driver stencil's no-kind bullet).
  That changes the stop's contract, so it needs a fresh review.
- `unrecorded-stop-trailing-way-forward-says-rerun` (F2): `unrecordedStopError` ends with the embedded stop text, whose own way forward says to re-run, contradicting the new "before any re-run" clause.
- `dead-loop-detail-omits-unrecorded-write` (F3): `loopExitStop`'s `loop.detail` lacks the unrecorded-stop error that `runLoop`'s detail carries.
- `doc-claims-error-opens-with-write-error` (F4): doc.go and comments say the error opens with the write's error; it does not.
