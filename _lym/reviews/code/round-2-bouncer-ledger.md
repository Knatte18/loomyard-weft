---
round: 2
ledger:
    - key: unreadable-snapshot-errors-no-way-forward
      rounds:
        - 1
      status: resolved
    - key: split-plan-part-gate-ignores-snapshots
      rounds:
        - 1
      status: resolved
    - key: no-gate-test-for-snapshot-member-glyph
      rounds:
        - 1
      status: resolved
    - key: rename-old-side-from-snapshot-unresolved
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: skip-switch-keeps-stale-ahead-scope
      rounds:
        - 1
      status: resolved
    - key: no-test-for-snapshot-without-plan-dir
      rounds:
        - 1
      status: resolved
    - key: plan-write-snapshot-wiring-untested
      rounds:
        - 1
      status: resolved
    - key: assertions-on-static-stencil-prose
      rounds:
        - 1
      status: resolved
---
Round 1 raised its findings around the plan-ahead snapshot exemption.
Round 2 reports them resolved except one: a Rename whose Old side names a member a snapshot plan creates.
The code, spec and stencil for it are unchanged since round 1.
The review now classes it `design`, states that the parent ruled it in scope,
and asks for the declaration to be derived from the snapshot plan's declaration head.
It leaves the C# case and a snapshot Rename's New side as stated exceptions.
It marks as unverified whether `quarry.Name` accepts a declaration whose unit the tree does not hold yet.
