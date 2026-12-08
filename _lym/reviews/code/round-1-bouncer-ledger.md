---
round: 1
ledger:
    - key: kept-description-duplicates-committed-summary
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: orch-role-contradicts-empty-landing-line
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: study-report-not-landed-as-file
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: class-docs-omit-empty-landing-line
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round.
The central finding is that the Finalize copy of the change description into `_lym/kept/description.md` rests on a false premise:
the darn writer's commit decorator already commits `_lym/landing/summary.md` into the run's records, and `lym report landed --extract` restores it.
Its fix redesigns the notice to name the committed description and the restoring verb, and replaces the Root-Cause trailer, so it needs a fresh review.
The orch-role wording and the class-doc enumerations are local corrections.
Whether to make a docs-profile study run commit its report as a file is the parent's call.
