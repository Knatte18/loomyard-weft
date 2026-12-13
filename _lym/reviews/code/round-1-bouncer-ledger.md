---
round: 1
ledger:
    - key: feature-draft-release-offer-unchecked
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: orch-choice-row-names-missing-command
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: sweep-takes-research-notes-before-orch
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: follow-up-note-claim-wider-than-report-dir
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: orch-choice-swallows-operator-rows
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: beamcli-doc-feature-note-covered-at-full
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: orch-go-ahead-list-omits-feature-note
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 opened seven findings, all still open.

- The feature-note row is held in code on the triage path but only in stencil prose on the draft-release offer.
- The orch-choice row text and its overview copy name `lym tender approve`; the command is `lym tenter approve`.
- The dobby sweep drafts research notes before the orch can take the research-note row's path.
- The claim that every landed research task files a follow-up note is wider than the report-directory condition that renders the instruction.
- The orch-role bullet on choices does not say that an option covered by another row keeps that row's cell.
- The beamcli package doc and the orch role's go-ahead list were not brought up to the feature-note row.
