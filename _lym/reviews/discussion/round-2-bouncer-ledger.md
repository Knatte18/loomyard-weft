---
round: 2
ledger:
  - {key: pilot-deadlock-test-blocks-waves, rounds: [1], status: resolved}
  - {key: settle-checks-transcript-shell-reads-writes, rounds: [1, 2], status: open, class: design, severity: MEDIUM, fix: design-wrong}
  - {key: second-lead-on-reported-area-refused, rounds: [1], status: resolved}
  - {key: git-guard-outside-shell-guard-table, rounds: [1], status: resolved}
  - {key: lint-flags-scribe-allowed-names, rounds: [1], status: resolved}
  - {key: refresh-merge-commits-early, rounds: [1], status: resolved}
  - {key: api-error-entry-rejects-worker, rounds: [1], status: resolved}
  - {key: nested-subagent-escapes-skill-check, rounds: [1], status: resolved}
  - {key: spot-check-limits-loosened-after-approval, rounds: [1], status: resolved}
  - {key: area-restore-undoes-other-areas-renames, rounds: [1], status: resolved}
  - {key: reopened-area-keeps-pass-and-green, rounds: [1], status: resolved}
  - {key: split-file-block-size-undefined, rounds: [1], status: resolved}
  - {key: foreign-write-missed-offender-settles-first, rounds: [1], status: resolved}
  - {key: settle-on-running-worker, rounds: [1], status: resolved}
  - {key: repair-block-has-no-claim, rounds: [1], status: resolved}
  - {key: stuck-block-no-verb, rounds: [1], status: resolved}
  - {key: comment-anchors-shift, rounds: [1], status: resolved}
  - {key: finish-unpassable-outside-scope-files, rounds: [1], status: resolved}
  - {key: skill-call-text-has-no-home, rounds: [1], status: resolved}
  - {key: hub-pause-leaves-leads-unstated, rounds: [1], status: resolved}
  - {key: lint-counts-moved-code-as-new, rounds: [1], status: resolved}
  - {key: formatter-reaches-other-claimed-files, rounds: [1], status: resolved}
  - {key: doc-proof-judges-file-not-change, rounds: [1], status: resolved}
  - {key: compared-as-code-table-open-ended, rounds: [1], status: resolved}
  - {key: coordinator-lacks-kind-skill-plugin, rounds: [1], status: resolved}
  - {key: lead-resume-on-other-account-unproven, rounds: [1], status: resolved}
  - {key: background-call-lifetime-unpinned, rounds: [1], status: resolved}
  - {key: live-trial-no-hub-command-actor, rounds: [1], status: resolved}
  - {key: rename-tools-empty-case, rounds: [1], status: resolved}
  - {key: scribe-version-awaited, rounds: [1], status: resolved}
  - {key: trailer-commit-records-side-only, rounds: [1], status: resolved}
  - {key: format-step-after-finish, rounds: [1, 2], status: open, class: design, severity: LOW, fix: mechanical}
  - {key: finish-ignores-gate-and-open-requests, rounds: [1], status: resolved}
  - {key: lead-own-session-unguarded, rounds: [1], status: resolved}
  - {key: coordinator-two-effort-instructions, rounds: [1], status: resolved}
  - {key: doc-go-over-limit-no-way-forward, rounds: [1], status: resolved}
  - {key: finding-count-names-no-command, rounds: [1], status: resolved}
  - {key: lint-messages-fit-old-rules-only, rounds: [1], status: resolved}
  - {key: none-kind-contradicts-proof-criterion, rounds: [1], status: resolved}
---

# Ledger after round 2

Round 1 raised 39 findings; round 2 resolved 37 and carries two.
No new key was opened.

- **Open, gating:** `settle-checks-transcript-shell-reads-writes`.
  Shell ownership of a rename block's files is settled, but the completeness check still asks a rename block to list and Read files that a rename tool changes through the shell.
- **Open, LOW:** `format-step-after-finish`.
  D17's Bound says the format step commits only whitespace, while the step can also remove unused imports.
- **Parent question:** `scribe-version-awaited` is answered by the arbiter's `Added after Discussion` entry.
  The review reports, under `## Rejected`, that the edits this entry prescribes are not yet made.
- **Not taken as findings:** the incremental round left its other new defects below BLOCKING under `## Rejected`.
