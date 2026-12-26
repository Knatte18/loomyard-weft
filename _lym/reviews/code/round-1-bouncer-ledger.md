---
round: 1
ledger:
  - key: operator-settles-accept-skips-checks
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: handed-over-low-design-finding-not-carried
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: decision-store-refusal-loops-at-goal-approval
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: other-goal-approval-passes-for-record
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: unreadable-events-file-reads-as-no-session
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: operator-settles-row-without-carry-over
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: docs-overstate-no-parent-awaited
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: approve-discussion-comment-stale
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: overview-motif-block-names-discussion-rows
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so nothing is carried forward.

The reviewer found every listed addition built and no unrequested scope. The weak part is the review before the operator's approval in a goal interview. It can end earlier than the ordinary rules allow, with open BLOCKING findings left unfixed, and it can drop a finding on the way to the operator. The other items are a refusal text that loops, a weak approval match, a swallowed read error, an unenforced spec requirement and stale wording.

The fix for the first key changes when a goal interview's review settles and what the spec says about it, so it needs a fresh review.
