---
round: 2
ledger:
    - key: hook-recording-not-recaptured
      rounds:
        - 1
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: ask-end-test-stubs-own-verb
      rounds:
        - 1
      status: resolved
    - key: elicitation-dropped-beside-open-ask
      rounds:
        - 1
      status: resolved
    - key: denied-call-ask-waits-for-batch-end
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: interrupted-ask-stays-open
      rounds:
        - 1
      status: resolved
    - key: idle-notice-after-ask-end-ignored
      rounds:
        - 1
      status: resolved
    - key: doc-overstates-state-restored-after-asks
      rounds:
        - 1
      status: resolved
---
Round 1 raised seven findings.
Round 2 reports five of them fixed and finds no new blocking defect in the changed hunks.

Two stay open, both waiting on work the parent's rulings ask for:

- `hook-recording-not-recaptured`: the hook-capture corpus case still holds the old recording. The parent has given leave for one tier3 run of `TestSmokeTurnsHookCapture` to record it again.
- `denied-call-ask-waits-for-batch-end`: the parent accepted the behaviour. What remains is the sentence in the Hooks section of `claudeengine/doc.go` that says an ask ends when its call ends even when denied or timed out.
