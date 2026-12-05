---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1: `contracts/orchrole/role-autonomy.md`, Reaching Slack, now reads "Report every status line in your pane only, a released line included:".
  The next line is unchanged.
  The pane-only rule covers status lines only, so a reply meant for the operator still opens with `[operator]` as `role-slack.md` says.
  Committed as `acd22d5ee`; `lym loom lint-comments` passed.
  No test added or changed, so no red-check applies.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

All four forks returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
