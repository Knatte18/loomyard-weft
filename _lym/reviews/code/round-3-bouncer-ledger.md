---
round: 3
ledger:
  - key: register-links-only-new-directories
    rounds: [1]
    status: resolved
  - key: failed-link-leaves-half-made-account-dir
    rounds: [1]
    status: resolved
  - key: run-args-refusal-no-way-forward
    rounds: [1]
    status: resolved
  - key: registry-decode-error-unnamed
    rounds: [1]
    status: resolved
  - key: register-accepts-non-directory-path
    rounds: [1]
    status: resolved
  - key: switchaccount-writes-default-usage-record
    rounds: [1]
    status: resolved
  - key: migration-registers-default-dir-link
    rounds: [1]
    status: resolved
  - key: stale-hub-registers-doc-comments
    rounds: [1]
    status: resolved
  - key: retired-key-rows-derive-want-from-code-under-test
    rounds: [1]
    status: resolved
  - key: blast-radius-names-less-than-diff-breaks
    rounds: [1]
    status: resolved
  - key: signal-ended-session-exit-code-minus-one
    rounds: [1]
    status: resolved
  - key: register-refuses-shared-file-link-on-native-windows
    rounds: [2, 3]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
---

Round 1 raised eleven findings, all resolved by round 2.
Round 2 raised F12 under `register-refuses-shared-file-link-on-native-windows`.
Round 3 carries it as F13, lowered to MEDIUM `consistency` after the operator's ruling dropped native Windows support.
Only the documented limit and its way forward are missing, in three named texts, so the fix is a local text addition.
