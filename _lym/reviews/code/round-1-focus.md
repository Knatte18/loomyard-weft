---
round: 1
focus:
  - "internal/hostwait/hostwait.go and internal/gitexec/hostgate.go: does a network failure (reset, timeout, host unreachable) start a wait of about 2 minutes that doubles on each further failure and clears on success, shared across hubs through the file under lymdirs, with safe concurrent and corrupt-file handling?"
  - "internal/gitexec/transport.go and gitexec.go: is a network failure told apart from a refused push where the host answered, so a refusal keeps only its per-branch backoff and never starts the machine-wide wait? Is every pusher and git network call to the host gated, and is a remote-helper address such as ext:: read as reaching no host?"
  - "internal/runpusher/run.go and start.go: does a row end, a landing, a run stop or takeover, and a board change trigger one hub-wide push round, with landings and board changes pushed at once, and does the timer-driven push go away without losing owed work?"
  - "internal/runpusher/run.go, internal/fabricengine/config.go and template.yaml: does the max-age fallback of about 10 minutes push owed work in a row that has not ended, and is the new or changed setting registered, documented and defaulted consistently (configreg_test.go)?"
  - "internal/pushledger/ledger.go: does the ledger change keep per-target backoff for refused pushes and stay readable to records written before the change?"
  - "Tests against the record: one showing a row end triggering a round, one showing the fallback pushing work in an unended row, and one showing a network failure on one hub holding back another hub's push to the same host until the wait ends. Does each exist, and does it check what its name states, with no loosened assertion in the changed pusher and ledger tests?"
  - "PATTERN.md and pattern/ edits (daemon-wakeups, lym-files, pair-remote): do they match the code and avoid naming the tooling?"
---

Seed focus for round 1, built from the decision record's Goal (milestone pushes with a max-age fallback, and machine-wide backoff per host) and the touched files in the review range.
