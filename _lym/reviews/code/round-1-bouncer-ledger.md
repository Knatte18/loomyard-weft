---
round: 1
ledger:
  - key: queued-hint-not-tied-to-command
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: queued-command-confirmed-without-waiting
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: retry-during-queued-compaction-retypes
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: reed-panes-pending-send-bullet-stale
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: pendingsend-type-doc-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: typeverified-doc-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: unrelated-session-start-counts-as-commands-own
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: reload-plugins-remote-control-resend-unchecked
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: queued-command-fails-on-foreign-or-unreadable-box
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 found no BLOCKING finding. The diff handles the main case: a command shown queued no longer fails as taken for a prompt, and a retried clear or compact types nothing once its session start is past the earlier paste.

The one gating item is the queued-hint reading, which matches the hint anywhere in the capture. The other open items are choices left to the author (waiting for a queued command, the retry window during compaction, attributing a session start, commands with no landing source), one lower-severity failure path after a command is seen queued, and three stale descriptions of the pending-send record.

Unverified by the review: the live rendering of the queued hint and where the queued text sits relative to it, and whether readiness reads idle during a compaction.
