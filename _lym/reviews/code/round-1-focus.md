---
round: 1
focus:
  - "internal/configcli/hubwide.go and configcli.go: does a config write still hold the records push lock across any wait on the network (push, retry or backoff), or does it now commit without the lock and leave the push to the pusher? Settle whether the change removes the ten-minute block from the goal."
  - "internal/configcli/hubwide.go: with the lock no longer held around the push, can a concurrent pusher and a config write now race on the records checkout (commit, rebase or ref update), and does any remaining lock scope still guard the commit itself?"
  - "internal/configcli/preset.go and preset_test.go: the diff removes code and a test there. Settle whether the removed behaviour was part of the lock-wait fix or is out-of-scope deletion, and whether coverage for what remains still checks what its name says."
  - "internal/configcli/configcli_integration_test.go: does the new or changed test exercise the blocked-push path (a pusher holding the lock during a network failure) and fail on the old code, or does it skip the changed path?"
  - "internal/configcli/doc.go: does the package doc describe the new locking and push behaviour accurately, and do comments in the changed files follow the repository's comment conventions?"
  - "The decision record has empty Scope, Decisions and Acceptance criteria sections: check the diff against the Goal's two stated ideas and judge whether the chosen one is applied consistently across every config-write entry point in internal/configcli, with no call site missed."
---

Round 1 seed. The record gives only a Goal, so the focus follows the diff's six files in internal/configcli.
