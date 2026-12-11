---
round: 1
ledger:
    - key: stale-repin-skips-session-status-line-count
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: tmuxrec-recordings-hand-edited
      rounds:
        - 1
      status: open
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: overview-slack-entry-describes-old-toggle
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: merge-danger-omits-duplicate-action-row
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round, so no key recurs.

- The main defect: the re-pin that runs on every op moves the global status formats to four lines but leaves each existing session's line count alone. Its fix adds new behaviour across sessions, which needs a fresh review.
- Four `tmuxrec` recordings were edited by hand under their old source line. This is relabeled to BLOCKING design as a `PATTERN-test-stand-ins` violation.
- Two text gaps remain: one sentence in `docs/overview.md` still describes the stepping toggle, and the Merge danger section does not name the doubled action row after an older build attaches.
