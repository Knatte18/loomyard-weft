---
round: 2
ledger:
    - key: slack-narrowing-enforcement-point
      rounds:
        - 1
      status: resolved
    - key: hard-cap-operator-alone-mark-at-full
      rounds:
        - 1
      status: resolved
    - key: accept-held-override-held-below-full
      rounds:
        - 1
      status: resolved
    - key: override-key-shape-unknown-to-configengine
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: run-agent-writes-beam-override
      rounds:
        - 1
      status: resolved
    - key: unread-or-absent-override-place
      rounds:
        - 1
      status: resolved
    - key: slack-thread-header-facts
      rounds:
        - 1
      status: resolved
    - key: pending-reply-state-holder
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: enforcement-per-row-mixed-cells
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: landing-notice-autonomy-cells-key
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: knock-off-opener-sole-parser
      rounds:
        - 1
      status: resolved
    - key: circling-way-forward-unread-level
      rounds:
        - 1
      status: resolved
    - key: acceptance-misses-refusals-and-rerender
      rounds:
        - 1
      status: resolved
    - key: report-line-inside-slack-reply
      rounds:
        - 1
      status: resolved
    - key: halts-operator-kinds-omit-tidy-remove-note
      rounds:
        - 1
      status: resolved
    - key: escalation-forward-settled-landed
      rounds:
        - 1
      status: resolved
    - key: knock-off-thread-reply-past-retention
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised 16 findings across two areas: the autonomy cell overrides and the Slack surface. The round-1 fixes resolved 12 of them.

Four round-1 keys reopen in round 2, each with a narrower defect in the fix that replaced the old text:

- `pending-reply-state-holder` (D5): the record now names a source for the pending answer, a creel `read` of mail from `<shortname>:SLACK`. That source is too wide: the relay's own `[slack relay]` notices come from the same mailbox, so reading one counts as an operator answer. D5 also still leaves the LogFilter fact unverified for Plan, and it leaves out creel's Stop-claim delivery path and the hook order that path depends on.
- `landing-notice-autonomy-cells-key` (D8): the fix adds `autonomy_cells` to `unnamedBeamKeys`. That list is matched exactly against keys, but `ChangedKeys` reports leaf keys such as `autonomy_cells.<cell>`, so every changed cell is still named. The fix is a prefix match, and the finding text spells it out.
- `enforcement-per-row-mixed-cells` (D7): `slack-operator-only` is held two ways. Go enforces it in the turn-end hook, and the role text binds the orch's own posts. D7's scan would mark the row `code` alone.
- `override-key-shape-unknown-to-configengine` (D8, LOW): the record should replace its `Unverified … Plan confirms it` sentence with the env module's `vars: {}` precedent.

New in round 2, and BLOCKING:

- `knock-off-thread-reply-past-retention` (D6): the relay reads threads only within `threadRetention` (24 hours), but D4 lets a knock-off wait with no time-out. A thread reply to an older knock-off is never read. A reply under the dobby's reminder line is read, but it arrives with no header.
