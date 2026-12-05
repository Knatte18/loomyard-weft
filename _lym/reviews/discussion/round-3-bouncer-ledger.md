---
round: 3
ledger:
    - key: one-write-create-release-cannot-release
      rounds:
        - 1
      status: resolved
    - key: outsider-text-via-removed-note
      rounds:
        - 1
      status: resolved
    - key: create-allow-list-refuses-ordinary-bundles
      rounds:
        - 1
      status: resolved
    - key: settle-batching-reads-nonexistent-run-level
      rounds:
        - 1
        - 2
        - 3
      status: resolved
    - key: cleared-skip-held-after-escalate
      rounds:
        - 1
        - 2
        - 3
      status: resolved
    - key: depends-on-and-release-owner-is-parent-call
      rounds:
        - 1
      status: resolved
    - key: orch-sweep-ignores-triage-skip
      rounds:
        - 1
      status: resolved
    - key: orch-sweep-second-taker-of-due-notes
      rounds:
        - 1
      status: resolved
    - key: haiku-100k-cap-unpinned
      rounds:
        - 1
      status: resolved
    - key: null-status-cannot-tell-release-from-draft
      rounds:
        - 2
        - 3
      status: resolved
    - key: record-not-aligned-with-arbiter-entry
      rounds:
        - 2
        - 3
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: added-entries-settle-release-oppositely
      rounds:
        - 2
        - 3
      status: resolved
---
Round 1 raised nine findings around who releases a task and the D6 settle and escalate mechanics; round 2 resolved seven.
Round 3 resolved the two D6 keys (F13, F14), and the parent's latest entry settled the release conflict (F10, F12) by withdrawing the agent's release.
One key stays open: the decision text still has the triage agent release tasks, against that entry (F15, carrying F11).
Its fix is a set of local edits the finding spells out, so it is `mechanical`.
