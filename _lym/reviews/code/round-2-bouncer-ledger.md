---
round: 2
ledger:
  - key: queued-hint-not-tied-to-command
    rounds: [1]
    status: resolved
  - key: queued-command-confirmed-without-waiting
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: retry-during-queued-compaction-retypes
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: reed-panes-pending-send-bullet-stale
    rounds: [1]
    status: resolved
  - key: pendingsend-type-doc-stale
    rounds: [1]
    status: resolved
  - key: typeverified-doc-stale
    rounds: [1]
    status: resolved
  - key: unrelated-session-start-counts-as-commands-own
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: reload-plugins-remote-control-resend-unchecked
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: queued-command-fails-on-foreign-or-unreadable-box
    rounds: [1]
    status: resolved
---

Round 1 found no BLOCKING finding and one gating item, the queued-hint reading that matched the hint anywhere in the capture. Round 2 reports it fixed: the reading is now tied to the command's own message line. The failure path on a foreign or unreadable box and the three stale descriptions of the pending-send record are fixed too.

The four items still open are choices a ruling already accepts: confirming a queued command before it runs, the retry window between a turn's Stop and the compact's session start, taking any session start of the landing source as the command's own, and no effect check for reload-plugins or remote-control resends. They stay open only because no added entry records the rulings.

Round 2 raised no new finding. Its tier0 gate on the two shuttleengine packages passed.
