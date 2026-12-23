---
round: 1
ledger:
  - {key: pilot-deadlock-test-blocks-waves, rounds: [1], status: open, class: design, severity: BLOCKING, fix: design-wrong}
  - {key: settle-checks-transcript-shell-reads-writes, rounds: [1], status: open, class: design, severity: BLOCKING, fix: design-wrong}
  - {key: second-lead-on-reported-area-refused, rounds: [1], status: open, class: design, severity: BLOCKING, fix: design-wrong}
  - {key: git-guard-outside-shell-guard-table, rounds: [1], status: open, class: design, severity: BLOCKING, fix: design-wrong}
  - {key: lint-flags-scribe-allowed-names, rounds: [1], status: open, class: design, severity: BLOCKING, fix: design-wrong}
  - {key: refresh-merge-commits-early, rounds: [1], status: open, class: design, severity: MEDIUM, fix: design-wrong}
  - {key: api-error-entry-rejects-worker, rounds: [1], status: open, class: design, severity: MEDIUM, fix: mechanical}
  - {key: nested-subagent-escapes-skill-check, rounds: [1], status: open, class: design, severity: MEDIUM, fix: design-wrong}
  - {key: spot-check-limits-loosened-after-approval, rounds: [1], status: open, class: design, severity: MEDIUM, fix: design-wrong}
  - {key: area-restore-undoes-other-areas-renames, rounds: [1], status: open, class: design, severity: MEDIUM, fix: design-wrong}
  - {key: reopened-area-keeps-pass-and-green, rounds: [1], status: open, class: design, severity: MEDIUM, fix: design-wrong}
  - {key: split-file-block-size-undefined, rounds: [1], status: open, class: design, severity: MEDIUM, fix: design-wrong}
  - {key: foreign-write-missed-offender-settles-first, rounds: [1], status: open, class: design, severity: MEDIUM, fix: design-wrong}
  - {key: settle-on-running-worker, rounds: [1], status: open, class: design, severity: MEDIUM, fix: design-wrong}
  - {key: repair-block-has-no-claim, rounds: [1], status: open, class: design, severity: MEDIUM, fix: design-wrong}
  - {key: stuck-block-no-verb, rounds: [1], status: open, class: design, severity: MEDIUM, fix: design-wrong}
  - {key: comment-anchors-shift, rounds: [1], status: open, class: design, severity: MEDIUM, fix: design-wrong}
  - {key: finish-unpassable-outside-scope-files, rounds: [1], status: open, class: design, severity: MEDIUM, fix: design-wrong}
  - {key: skill-call-text-has-no-home, rounds: [1], status: open, class: design, severity: MEDIUM, fix: design-wrong}
  - {key: hub-pause-leaves-leads-unstated, rounds: [1], status: open, class: design, severity: MEDIUM, fix: design-wrong}
  - {key: lint-counts-moved-code-as-new, rounds: [1], status: open, class: design, severity: MEDIUM, fix: design-wrong}
  - {key: formatter-reaches-other-claimed-files, rounds: [1], status: open, class: design, severity: MEDIUM, fix: design-wrong}
  - {key: doc-proof-judges-file-not-change, rounds: [1], status: open, class: design, severity: MEDIUM, fix: design-wrong}
  - {key: compared-as-code-table-open-ended, rounds: [1], status: open, class: design, severity: MEDIUM, fix: design-wrong}
  - {key: coordinator-lacks-kind-skill-plugin, rounds: [1], status: open, class: design, severity: MEDIUM, fix: design-wrong}
  - {key: lead-resume-on-other-account-unproven, rounds: [1], status: open, class: design, severity: MEDIUM, fix: design-wrong}
  - {key: background-call-lifetime-unpinned, rounds: [1], status: open, class: design, severity: MEDIUM, fix: design-wrong}
  - {key: live-trial-no-hub-command-actor, rounds: [1], status: open, class: design, severity: MEDIUM, fix: design-wrong}
  - {key: rename-tools-empty-case, rounds: [1], status: open, class: design, severity: MEDIUM, fix: design-wrong}
  - {key: scribe-version-awaited, rounds: [1], status: open, class: decision, severity: MEDIUM, fix: design-wrong}
  - {key: trailer-commit-records-side-only, rounds: [1], status: open, class: design, severity: LOW, fix: design-wrong}
  - {key: format-step-after-finish, rounds: [1], status: open, class: design, severity: LOW, fix: mechanical}
  - {key: finish-ignores-gate-and-open-requests, rounds: [1], status: open, class: design, severity: LOW, fix: design-wrong}
  - {key: lead-own-session-unguarded, rounds: [1], status: open, class: design, severity: LOW, fix: mechanical}
  - {key: coordinator-two-effort-instructions, rounds: [1], status: open, class: design, severity: LOW, fix: mechanical}
  - {key: doc-go-over-limit-no-way-forward, rounds: [1], status: open, class: design, severity: LOW, fix: mechanical}
  - {key: finding-count-names-no-command, rounds: [1], status: open, class: design, severity: LOW, fix: mechanical}
  - {key: lint-messages-fit-old-rules-only, rounds: [1], status: open, class: consistency, severity: LOW, fix: mechanical}
  - {key: none-kind-contradicts-proof-criterion, rounds: [1], status: open, class: consistency, severity: LOW, fix: mechanical}
---

# Ledger after round 1

All 39 findings of round 1 are open and new. Entries stand in the review's order, F1 to F39.

- **Blocking:** pilot deadlock, settle checks against shell reads and writes, a second lead on a reported area, the git guard outside the shell guard table, and lint rules stricter than scribe.
- **Recurring themes:** the settle and claim protocol, state that survives a reopened or restored area, verbs or ways forward that are missing, and tool facts without a pin.
- **For the parent:** `scribe-version-awaited` is the one `decision` finding.
