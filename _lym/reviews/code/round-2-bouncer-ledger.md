---
round: 2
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
    rounds: [2]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
---

Round 1 raised eleven findings; round 2 reports all of them resolved.
Round 2 raised one new finding, F12, under `register-refuses-shared-file-link-on-native-windows`.
On native Windows `fslink.CreateFileLink` always refuses, so register refuses a number whose account directory lacks a shared file.
The round-1 fix for `register-links-only-new-directories` extended linking to existing directories, which widened this refusal.
F12 is BLOCKING and class `decision`, and its fix chooses between skipping file links on Windows with a warning and stating the limit with its way forward.
