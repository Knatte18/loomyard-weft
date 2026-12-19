---
round: 1
ledger:
    - key: test-handwrites-peerdirs-error
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: orch-role-slack-ties-machine-mail-to-button
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: agent-addressing-held-by-omits-creelcli
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: post-help-drops-wait-reply-expects-reply
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: d3-shared-reader-is-per-meeting-predicate
      rounds:
        - 1
      status: open
      class: scope
      severity: NIT
      fix: mechanical
---
Round 1 is the first round.
The one gating item is the test stand-in: `TestSlackBridge` and `readySlackBridge` in `internal/creelcli` hand-write the `peerDirs` error, so the meeting-record read error is never provoked in the real module.
The rest are wording and shape items: the orch role's Slack file, the Held by line in `pattern/PATTERN-agent-addressing.md`, the `--wait-reply` flag usage, and the shape of the shared carries-mail rule (the review says the predicate already meets the record's D3).
The review raised no finding against the send gate's behaviour, the refusal texts or the gate order.
