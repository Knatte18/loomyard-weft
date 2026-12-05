---
round: 2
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
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: cleared-skip-held-after-escalate
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: LOW
      fix: mechanical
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
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: record-not-aligned-with-arbiter-entry
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: added-entries-settle-release-oppositely
      rounds:
        - 2
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised nine findings around who releases a task and the D6 settle and escalate mechanics.
Round 2 resolved seven of them.
The two D6 keys remain open as LOW carries (F13, F14), each a local correction.
The release path produced new round 2 keys: the nil-versus-empty status signal (F10), the missing alignment with the arbiter's entry (F11), and the parent-only conflict between two added entries (F12).
